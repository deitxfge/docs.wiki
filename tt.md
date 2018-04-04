# 目的
根据客户端提供的一首歌曲的FP值，在服务器的歌曲库中找出匹配或相关的歌曲，并返回其物料信息。
# 共用数据结构
每首歌曲的fp包含512（根据fp的秒数有关，3秒为256-257个fp，6秒为512-515个fp）。
- ind2_t

        struct ind2_t
        {
        	unsigned int fp;//指纹
        	unsigned int musicidx(music_id);//读取fp文件的顺序id
        	unsigned int fpidx(fp_off);//fp在每首歌曲的fp位置
        };
        如：fps={1,2,3,4,5...512}
        fp=3对应的数据存放为       fp3.fp = 3; 
                                fp3.musicidx=0;
                                fp3.fpidx=3;
- ind1_t

        struct ind1_t
        {
        	unsigned long ind2_off:48;// 记录偏移位置，即fp散列在index2数组中的起始位置
        	unsigned long ind2_num:16;// 记录冲突的fp个数（具有相同key的fp数）
        }; 
# 建索引


# 查询