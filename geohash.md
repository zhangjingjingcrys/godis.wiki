## 1.redis相关指令
 

3.2 版本开始，Redis开始支持对地理位置的运算功能，目前支持以下6种指令

geoadd: 增加地理位置的坐标。
geodist: 获取两个地理位置的距离。
geohash: 获取地理位置的GeoHash值
geopos: 获取地理位置的坐标。
georadius: 根据给定经纬度坐标获取指定范围内的地理位置集合。
georadiusbymember: 根据给定地理位置获取指定范围内的地理位置集合。
网上有很多文章谈论了geohash的基本原理，把经纬度范围按照实际的输入值不断的划分区间，得到两个二进制数，然后交叉位算法结合成一个64的整数，最后base32编码(参照geohash算法原理)。现在我从源码(4.0.8版本)分析下这个过程
### 1.1 geoadd 
127.0.0.1:6379> GEOADD Sicily 13.361389 38.115556 "Palermo"   // geoadd location-set longitude latitude name [longitude latitude name ...]
GEOADD 命令每次可以添加一个或多个经纬度地理位置。 其中 location-set 为储存地理位置的集合， 而 longitude 、 latitude和 name 则分别为地理位置的经度、纬度、名字
 

void geoaddCommand(client *c) {
    /* Check arguments number for sanity. */
    if ((c->argc - 2) % 3 != 0) { //参数校验
        /* Need an odd number of arguments if we got this far... */
        addReplyError(c, "syntax error. Try GEOADD key [x1] [y1] [name1] "
                         "[x2] [y2] [name2] ... ");
        return;
    }
 
    int elements = (c->argc - 2) / 3; //坐标数
    int argc = 2+elements*2; /* ZADD key score ele ... */
    robj **argv = zcalloc(argc*sizeof(robj*));
    argv[0] = createRawStringObject("zadd",4);
    argv[1] = c->argv[1]; /* key */
    incrRefCount(argv[1]);
 
    /* Create the argument vector to call ZADD in order to add all
     * the score,value pairs to the requested zset, where score is actually
     * an encoded version of lat,long. */
    int i;
    for (i = 0; i < elements; i++) {
        double xy[2];
        // 提取用户输入的经度和纬度
        if (extractLongLatOrReply(c, (c->argv+2)+(i*3),xy) == C_ERR) {
            for (i = 0; i < argc; i++)
                if (argv[i]) decrRefCount(argv[i]);
            zfree(argv);
            return;
        }
 
        /* Turn the coordinates into the score of the element. */
        GeoHashBits hash; // 根据坐标计算出 geohash 值
        geohashEncodeWGS84(xy[0], xy[1], GEO_STEP_MAX, &hash);
        GeoHashFix52Bits bits = geohashAlign52Bits(hash);
        robj *score = createObject(OBJ_STRING, sdsfromlonglong(bits));  //将 52 位 geohash 作为分值记录到元素里面
        robj *val = c->argv[2 + i * 3 + 2];
        argv[2+i*2] = score;
        argv[3+i*2] = val;
        incrRefCount(val);
    }
 
    /* Finally call ZADD that will do the work for us. */
    replaceClientCommandVector(c,argc,argv);
    zaddCommand(c);
}
进行参数校验后，xy的存储值是{13.361389000000001, 38.115555999999998}

geohashEncodeWGS84进行hash值计算，最终走到geohashEncode 方法中
传入参数longitude=13.361389000000001, latitude=38.115555999999998, step=26

计算lat_offset=(latitude - lat_range->min) / (lat_range->max - lat_range->min)=0.72407436883402632 

long_offset=0.53711496944444437

按照step 偏移之后  lat_offset=48591808.343968511  long_offset=36045175.436811373 

最终走到了interleave64 方法

int geohashEncode(const GeoHashRange *long_range, const GeoHashRange *lat_range,
                  double longitude, double latitude, uint8_t step,
                  GeoHashBits *hash) {
    /* Check basic arguments sanity. */
    if (hash == NULL || step > 32 || step == 0 ||
        RANGEPISZERO(lat_range) || RANGEPISZERO(long_range)) return 0;
 
    /* Return an error when trying to index outside the supported
     * constraints. */ //范围判断
    if (longitude > 180 || longitude < -180 ||
        latitude > 85.05112878 || latitude < -85.05112878) return 0;
 
    hash->bits = 0;
    hash->step = step;
 
    if (latitude < lat_range->min || latitude > lat_range->max ||
        longitude < long_range->min || longitude > long_range->max) {
        return 0;
    }
    //计算 经纬度偏移
    double lat_offset =
        (latitude - lat_range->min) / (lat_range->max - lat_range->min);
    double long_offset =
        (longitude - long_range->min) / (long_range->max - long_range->min);
 
    /* convert to fixed point based on the step size */ //
    lat_offset *= (1 << step);
    long_offset *= (1 << step);
    hash->bits = interleave64(lat_offset, long_offset);
    return 1;
}
 

interleave64方法是把两个二进制数合并成一个，我使用go测试了这个算法，得出结果是3479099956230698
package main
 
import (
   "fmt"
)
 
func main() {
   var x int32 = 48591808
   var y int32 = 36045175
   fmt.Println(interleave64(x, y))
}
 
/*
lat 放在偶数位，lng放在奇数位
 */
func interleave64(latOffset int32, lngOffset int32) uint64{
   B :=[]uint64{0x5555555555555555, 0x3333333333333333,
      0x0F0F0F0F0F0F0F0F, 0x00FF00FF00FF00FF,
      0x0000FFFF0000FFFF}
   S :=[]uint8{1, 2, 4, 8, 16}
   x := uint64(latOffset)
   y := uint64(lngOffset)
   x = (x | (x << S[4])) & B[4];//第一轮
   y = (y | (y << S[4])) & B[4];
 
   x = (x | (x << S[3])) & B[3];//第二轮
   y = (y | (y << S[3])) & B[3];
 
   x = (x | (x << S[2])) & B[2];//第三轮
   y = (y | (y << S[2])) & B[2];
 
   x = (x | (x << S[1])) & B[1];
   y = (y | (y << S[1])) & B[1];
 
   x = (x | (x << S[0])) & B[0];
   y = (y | (y << S[0])) & B[0];
 
   return x|(y<<1)
}
我们都知道位运算的代价比其他符号运算都低，所以当一个方法只使用位运算且运算次数与其他不纯使用位运算的方法相等时，所用的时间肯定是最短的，甚至即使运算次数比其他 方法多，也是有可能花的时间短的。因此在源码中经常会看到位运算，附录中的相关文章有一篇详细的介绍了所有位运算的相关算法。

首先说明下：interleave64 算法中，第一位按照奇数位算。比如：lat=0101(偶数位) lng=1001(奇数位) 结果=10010011
这个算法是怎么得到这个结果的，用具体的例子感受下，x=0X02E573C0 Y=0X02260177

第一轮操作后 x=02E5 0000 73C0

第二轮操作后 x=02 00E5 0073 00C0

第三轮操作后 x=2 0E05 0703 0C00

。。。

如果经过5轮操作后把x的每一位二进制数都以0隔开，y也是如此，最后一步把y左移一位，这样x和y每一位二进制的数都彻底错开了，以或运算完美结束

最后redis把这个值存储起来，给客户端回复

### 1.2 geopos
deinterleave64 算法把geohash 反解为经纬度
static inline uint64_t deinterleave64(uint64_t interleaved) {
    static const uint64_t B[] = {0x5555555555555555ULL, 0x3333333333333333ULL,
                                 0x0F0F0F0F0F0F0F0FULL, 0x00FF00FF00FF00FFULL,
                                 0x0000FFFF0000FFFFULL, 0x00000000FFFFFFFFULL};
    static const unsigned int S[] = {0, 1, 2, 4, 8, 16};
 
    uint64_t x = interleaved;
    uint64_t y = interleaved >> 1;
 
    x = (x | (x >> S[0])) & B[0];
    y = (y | (y >> S[0])) & B[0];
 
    x = (x | (x >> S[1])) & B[1];
    y = (y | (y >> S[1])) & B[1];
 
    x = (x | (x >> S[2])) & B[2];
    y = (y | (y >> S[2])) & B[2];
 
    x = (x | (x >> S[3])) & B[3];
    y = (y | (y >> S[3])) & B[3];
 
    x = (x | (x >> S[4])) & B[4];
    y = (y | (y >> S[4])) & B[4];
 
    x = (x | (x >> S[5])) & B[5];
    y = (y | (y >> S[5])) & B[5];
 
    return x | (y << 32);
}

### 1.3 geodist
127.0.0.1:6379> GEOADD Sicily 15.087269 37.502669 "Catania"
(integer) 1
(2.15s)
127.0.0.1:6379> GEODIST Sicily Palermo Catania
"166274.1516"
(1.88s)
127.0.0.1:6379> GEODIST Sicily Palermo Catania km
"166.2742"

当程序获取到这两个name后，通过存储的geohash反向解出经纬度，然后通过大圆距离公式计算出结果，以下是计算距离的方法，附录的文章中有介绍其推导过程

/* Calculate distance using haversin great circle distance formula. */
double geohashGetDistance(double lon1d, double lat1d, double lon2d, double lat2d) {
    double lat1r, lon1r, lat2r, lon2r, u, v;
    lat1r = deg_rad(lat1d);
    lon1r = deg_rad(lon1d);
    lat2r = deg_rad(lat2d);
    lon2r = deg_rad(lon2d);
    u = sin((lat2r - lat1r) / 2);
    v = sin((lon2r - lon1r) / 2);
    return 2.0 * EARTH_RADIUS_IN_METERS *
           asin(sqrt(u * u + cos(lat1r) * cos(lat2r) * v * v));
}

### 1.4 geohash
void geohashCommand(client *c) {
    char *geoalphabet= "0123456789bcdefghjkmnpqrstuvwxyz"; //计算base32编码的字母表
    int j;
 
    /* Look up the requested zset */ //获取储存位置的有序集合
    robj *zobj = lookupKeyRead(c->db, c->argv[1]);
    if (zobj && checkType(c, zobj, OBJ_ZSET)) return;
 
    /* Geohash elements one after the other, using a null bulk reply for
     * missing elements. */
    addReplyMultiBulkLen(c,c->argc-2);
    for (j = 2; j < c->argc; j++) {
        double score;
        if (!zobj || zsetScore(zobj, c->argv[j]->ptr, &score) == C_ERR) {
            addReply(c,shared.nullbulk); // 位置不存在，直接返回空值
        } else {
            /* The internal format we use for geocoding is a bit different
             * than the standard, since we use as initial latitude range
             * -85,85, while the normal geohashing algorithm uses -90,90.
             * So we have to decode our position and re-encode using the
             * standard ranges in order to output a valid geohash string. */
 
            /* Decode... */
            double xy[2];
            if (!decodeGeohash(score,xy)) { //score = 交叉位之后的hash值
                addReply(c,shared.nullbulk);
                continue;
            }
 
            /* Re-encode */ //重新计算了一遍hash
            GeoHashRange r[2];
            GeoHashBits hash;
            r[0].min = -180;
            r[0].max = 180;
            r[1].min = -90;
            r[1].max = 90;
            geohashEncode(&r[0],&r[1],xy[0],xy[1],26,&hash);
 
            char buf[12];
            int i;
            for (i = 0; i < 11; i++) { //计算base32编码
                int idx = (hash.bits >> (52-((i+1)*5))) & 0x1f;
                buf[i] = geoalphabet[idx];
            }
            buf[11] = '\0';
            addReplyBulkCBuffer(c,buf,11);
        }
    }
}
由代码中看出先通过存储的hash值解出经纬度的值，返回又进行了一遍hash，最终的base32是在第二次的hash值计算的。

因为geohash算法输入的是整数，对于原始输入的值有一点精度的损失，可以通过下面验证。



 

### 1.5 georadius 和georadiusbymember
这两个命令都是调用georadiusGeneric方法

 

 

## 相关文章
redis geohash介绍：https://yq.aliyun.com/articles/62844#comment

geohash 核心原理解析：http://www.cnblogs.com/LBSer/p/3310455.html?spm=a2c4e.11153940.blogcont62844.10.14b97beeQTZaeN

geohash算法原理： http://www.cnblogs.com/dengxinglin/archive/2012/12/14/2817761.html?spm=a2c4e.11153940.blogcont62844.12.e4747beeY3CTka

位运算全集：https://graphics.stanford.edu/~seander/bithacks.html#InterleaveTableObvious

位运算（中文版，翻译不全）：https://www.cnblogs.com/gongxijun/p/3249725.html

球面距离公式：https://oracle-abc.wikidot.com/zh-blog:20

地理空间距离计算及优化：https://blog.csdn.net/u011001084/article/details/52980834
