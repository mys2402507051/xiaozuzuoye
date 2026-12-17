<script setup>
import { onMounted, ref, shallowRef, watch } from 'vue'
import { ElMessage } from 'element-plus'
import { Search } from '@element-plus/icons-vue'
import { chaxunSuyuanShijianzhou } from '../api/suyuanApi.js'
import { heyanDanzhengWenjian } from '../api/danzhengApi.js'
import { syDuanHaxi, syGeshihuaShijian } from '../gongju/syGeshihua.js'
import { syQuanwangShuaxinXinhao, syQuanwangShuaxinZhong } from '../gongju/syShuaxinTongzhi.js'

const dangqianYe = ref('chaxun')

// ---------- 溯源时间轴 ----------
const chaxunMa = ref('')
const chaxunZhong = ref(false)
const chaxunJieguo = ref(null)
const chaxunCuowu = ref('')
const zhanKaiBiao = ref({})

async function zhixingChaxun() {
    const suyuanMa = chaxunMa.value.trim()
    if (!suyuanMa) {
        ElMessage.warning('请输入溯源码')
        return
    }

    chaxunZhong.value = true
    syQuanwangShuaxinZhong.value = true
    chaxunCuowu.value = ''
    chaxunJieguo.value = null
    try {
        chaxunJieguo.value = await chaxunSuyuanShijianzhou(suyuanMa)
    } catch (err) {
        chaxunCuowu.value = err.message
    } finally {
        chaxunZhong.value = false
        syQuanwangShuaxinZhong.value = false
    }
}

function qiehuanZhanKai(bianhao) {
    zhanKaiBiao.value[bianhao] = !zhanKaiBiao.value[bianhao]
}

function shijianYanse(shijian) {
    if (shijian.youQianming && shijian.qianmingYouxiao) {
        return '#0f8a72'
    }
    if (shijian.youQianming && !shijian.qianmingYouxiao) {
        return '#d9534f'
    }
    return '#909399'
}

// ---------- 单证验真 ----------
const heyanWenjian = shallowRef(null)
const heyanSuyuanMa = ref('')
const heyanZhong = ref(false)
const heyanJieguo = ref(null)

const zhuangtaiWenben = {
    yizhi: '指纹一致，单证真实未被篡改',
    lian_yichang: '指纹一致，但底层链校验异常',
    yicuangai: '指纹不匹配，疑似被篡改',
    wu_cunzheng: '该溯源码尚未存证单证',
    weizhaodao: '全链未检索到匹配存证'
}

function xuanzeHeyanWenjian(uploadFile) {
    heyanWenjian.value = uploadFile?.raw || null
    heyanJieguo.value = null
}

async function tijiaoHeyan() {
    if (!heyanWenjian.value) {
        ElMessage.warning('请先选择待验真的单证文件')
        return
    }

    heyanZhong.value = true
    try {
        heyanJieguo.value = await heyanDanzhengWenjian(heyanWenjian.value, heyanSuyuanMa.value)
    } catch (err) {
        ElMessage.error(err.message)
    } finally {
        heyanZhong.value = false
    }
}

function heyanLeixing(jieguo) {
    if (!jieguo) {
        return 'info'
    }
    if (jieguo.heyanTongguo) {
        return 'success'
    }
    return jieguo.zhuangtai === 'wu_cunzheng' || jieguo.zhuangtai === 'weizhaodao' ? 'warning' : 'error'
}

function pipeiJilu(jieguo) {
    return jieguo?.pipeiJilu || jieguo?.lianshangDanzhengLiebiao || []
}

// 侧边栏“刷新全网状态”时，若已查询过则重新拉取
watch(syQuanwangShuaxinXinhao, () => {
    if (chaxunMa.value.trim() && chaxunJieguo.value) {
        zhixingChaxun()
    }
})

onMounted(() => {
    // 页面打开时带着上次查询的溯源码时可自动查询（可选）
    if (chaxunMa.value.trim()) {
        zhixingChaxun()
    }
})
</script>

<template>
    <section class="sy-yemian">
        <div class="sy-yemiantoubu sy-jianju-xia">
            <div>
                <h1 class="sy-yemianbiaoti">扫码溯源与验真</h1>
                <p class="sy-fubiaoti">输入溯源码聚合全链流转记录并逐条验签，也可上传单证原件比对链上指纹</p>
            </div>
        </div>

        <el-tabs v-model="dangqianYe" class="sy-kapian suoyin-ye">
            <el-tab-pane label="① 溯源时间轴" name="chaxun">
                <el-card shadow="never" class="sy-kapian sy-jianju-xia">
                    <div class="chaxun-qu">
                        <el-input
                            v-model="chaxunMa"
                            placeholder="请输入溯源码，如 FTP-2026-0001"
                            clearable
                            class="chaxun-shuru"
                            @keyup.enter="zhixingChaxun"
                        />
                        <el-button type="primary" :loading="chaxunZhong" @click="zhixingChaxun">查询溯源</el-button>
                    </div>
                </el-card>

                <el-alert v-if="chaxunCuowu" type="error" show-icon :closable="false" :title="chaxunCuowu" class="sy-jianju-xia" />

                <template v-if="chaxunJieguo">
                    <el-alert
                        :type="chaxunJieguo.lianZhuangtai?.lianYouxiao ? 'success' : 'error'"
                        :closable="false"
                        show-icon
                        :title="chaxunJieguo.lianZhuangtai?.lianYouxiao
                            ? '底层区块链整链校验通过，溯源记录可信'
                            : '底层区块链校验异常，请检查节点账本'"
                        class="sy-jianju-xia"
                    >
                        <template #default>
                            <div class="lian-zhaiyao">
                                <span>读数节点：{{ chaxunJieguo.lianZhuangtai?.laiyuanMingcheng }}</span>
                                <span>链上区块数：{{ chaxunJieguo.lianZhuangtai?.zongQukuaiShu }}</span>
                                <span v-if="chaxunJieguo.lianZhuangtai?.jiaoyanYuanyin">
                                    异常原因：{{ chaxunJieguo.lianZhuangtai.jiaoyanYuanyin }}
                                </span>
                            </div>
                        </template>
                    </el-alert>

                    <el-card shadow="never" class="sy-kapian sy-jianju-xia">
                        <template #header>
                            <div class="sy-mokuaitoubu">
                                <span class="sy-mokuaibiaoti">商品档案：{{ chaxunJieguo.shangpinXinxi?.shangpinMingcheng }}</span>
                                <div class="tongji-biaoqian">
                                    <el-tag type="warning" effect="plain">溯源码 {{ chaxunJieguo.suyuanMa }}</el-tag>
                                    <el-tag type="info">流转记录 {{ chaxunJieguo.tongji?.zongJiluShu }}</el-tag>
                                    <el-tag type="info">含单证 {{ chaxunJieguo.tongji?.danzhengShu }}</el-tag>
                                    <el-tag type="success">验签通过 {{ chaxunJieguo.tongji?.yiQianmingShu }}</el-tag>
                                </div>
                            </div>
                        </template>

                        <el-descriptions :column="3" border size="small">
                            <el-descriptions-item label="商品编码">
                                {{ chaxunJieguo.shangpinXinxi?.shangpinBianma || '-' }}
                            </el-descriptions-item>
                            <el-descriptions-item label="原产地">
                                {{ chaxunJieguo.shangpinXinxi?.yuanchandi || '-' }}
                            </el-descriptions-item>
                            <el-descriptions-item label="规格">
                                {{ chaxunJieguo.shangpinXinxi?.guige || '-' }}
                            </el-descriptions-item>
                            <el-descriptions-item label="批次号">
                                {{ chaxunJieguo.shangpinXinxi?.piciHao || '-' }}
                            </el-descriptions-item>
                            <el-descriptions-item label="建档时间">
                                {{ syGeshihuaShijian(chaxunJieguo.shangpinXinxi?.chuangjianShijian) }}
                            </el-descriptions-item>
                            <el-descriptions-item label="溯源码">
                                {{ chaxunJieguo.suyuanMa }}
                            </el-descriptions-item>
                        </el-descriptions>
                    </el-card>

                    <el-card shadow="never" class="sy-kapian">
                        <template #header>
                            <span class="sy-mokuaibiaoti">跨境流转时间轴</span>
                        </template>

                        <el-empty v-if="!chaxunJieguo.shijianzhou?.length" description="该商品暂无链上流转记录" />

                        <el-timeline v-else>
                            <el-timeline-item
                                v-for="shijian in chaxunJieguo.shijianzhou"
                                :key="shijian.shijianBianhao"
                                :timestamp="syGeshihuaShijian(shijian.shijianchuo)"
                                :color="shijianYanse(shijian)"
                                placement="top"
                            >
                                <div class="shijian-ka">
                                    <div class="shijian-toubu">
                                        <div class="shijian-biaoti">
                                            <span class="huanjie-mingcheng">{{ shijian.huanjieMingcheng }}</span>
                                            <el-tag size="small" effect="plain">{{ shijian.jueseMingcheng }}</el-tag>
                                            <el-tag
                                                v-if="shijian.youQianming"
                                                size="small"
                                                :type="shijian.qianmingYouxiao ? 'success' : 'danger'"
                                            >
                                                {{ shijian.qianmingYouxiao ? '签名有效' : '签名无效' }}
                                            </el-tag>
                                            <el-tag v-else size="small" type="info">无签名</el-tag>
                                        </div>
                                        <el-button link type="primary" @click="qiehuanZhanKai(shijian.shijianBianhao)">
                                            {{ zhanKaiBiao[shijian.shijianBianhao] ? '收起详情' : '展开详情' }}
                                        </el-button>
                                    </div>

                                    <div class="shijian-zhaiyao">
                                        <span>地点：{{ shijian.didian || '-' }}</span>
                                        <span>操作角色：{{ shijian.caozuoJuese }}</span>
                                        <span>区块高度：#{{ shijian.qukuaiSuoyin }}</span>
                                    </div>

                                    <div v-if="shijian.beizhu" class="shijian-beizhu">备注：{{ shijian.beizhu }}</div>

                                    <el-descriptions
                                        v-if="zhanKaiBiao[shijian.shijianBianhao]"
                                        :column="1"
                                        border
                                        size="small"
                                        class="sy-jianju-shang"
                                    >
                                        <el-descriptions-item label="事件编号">{{ shijian.shijianBianhao }}</el-descriptions-item>
                                        <el-descriptions-item label="环节标识">{{ shijian.huanjie }}</el-descriptions-item>
                                        <el-descriptions-item label="区块哈希">
                                            <span class="sy-dengkuan">{{ shijian.qukuaiHash }}</span>
                                        </el-descriptions-item>
                                        <el-descriptions-item label="前块哈希">
                                            <span class="sy-dengkuan">{{ shijian.qianYikuaiHash }}</span>
                                        </el-descriptions-item>
                                        <el-descriptions-item v-if="shijian.danzhengHash" label="关联单证">
                                            {{ shijian.danzhengMingcheng || '-' }}
                                            <div class="sy-dengkuan">{{ shijian.danzhengHash }}</div>
                                        </el-descriptions-item>
                                        <el-descriptions-item label="验签说明">
                                            {{ shijian.qianmingShuoming || '-' }}
                                        </el-descriptions-item>
                                    </el-descriptions>

                                    <div v-else-if="shijian.danzhengHash" class="shijian-danzheng">
                                        关联单证：{{ shijian.danzhengMingcheng }}
                                        <span class="sy-dengkuan">（{{ syDuanHaxi(shijian.danzhengHash) }}）</span>
                                    </div>
                                </div>
                            </el-timeline-item>
                        </el-timeline>
                    </el-card>
                </template>

                <el-empty v-else-if="!chaxunZhong" description="输入溯源码后查询完整跨境流转链路" />
            </el-tab-pane>

            <el-tab-pane label="② 单证验真" name="heyan">
                <el-card shadow="never" class="sy-kapian">
                    <template #header>
                        <span class="sy-mokuaibiaoti">上传单证原件比对链上指纹</span>
                    </template>

                    <el-input
                        v-model="heyanSuyuanMa"
                        placeholder="可选：限定溯源码，如 FTP-2026-0001"
                        clearable
                        class="heyan-shuru"
                    />

                    <el-upload
                        drag
                        :auto-upload="false"
                        :limit="1"
                        :on-change="xuanzeHeyanWenjian"
                        :on-remove="() => (heyanWenjian = null)"
                    >
                        <el-icon class="shangchuan-tubiao"><Search /></el-icon>
                        <div class="shangchuan-wenben">上传待验真的单证原件</div>
                        <div class="shangchuan-tishi">验真只重新计算 SHA-256，不会保存上传文件</div>
                    </el-upload>

                    <el-button
                        type="warning"
                        class="sy-jianju-shang"
                        :loading="heyanZhong"
                        @click="tijiaoHeyan"
                    >
                        开始验真
                    </el-button>

                    <el-alert
                        v-if="heyanJieguo"
                        :type="heyanLeixing(heyanJieguo)"
                        show-icon
                        :closable="false"
                        :title="zhuangtaiWenben[heyanJieguo.zhuangtai] || '验真完成'"
                        class="sy-jianju-shang"
                    >
                        <div class="jieguo-hang">{{ heyanJieguo.xiaoxi }}</div>
                        <div class="jieguo-hang">上传文件：{{ heyanJieguo.shangchuanWenjianming }}</div>
                        <div class="jieguo-hang sy-dengkuan">文件指纹：{{ heyanJieguo.shangchuanHash }}</div>

                        <el-table
                            v-if="pipeiJilu(heyanJieguo).length"
                            :data="pipeiJilu(heyanJieguo)"
                            size="small"
                            border
                            class="sy-jianju-shang"
                        >
                            <el-table-column prop="suyuanMa" label="溯源码" width="150" />
                            <el-table-column prop="huanjieMingcheng" label="环节" min-width="130" />
                            <el-table-column label="区块" width="80" align="center">
                                <template #default="{ row }">#{{ row.qukuaiSuoyin }}</template>
                            </el-table-column>
                        </el-table>
                    </el-alert>
                </el-card>
            </el-tab-pane>
        </el-tabs>
    </section>
</template>

<style scoped>
.suoyin-ye :deep(.el-tabs__header) {
    margin: 0;
    padding: 6px 14px 0;
}

.sy-kapian.suoyin-ye {
    padding: 4px 0 0;
}

.chaxun-qu {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
}

.chaxun-shuru {
    flex: 1 1 260px;
    min-width: 200px;
    max-width: 420px;
}

.lian-zhaiyao {
    display: flex;
    flex-wrap: wrap;
    gap: 18px;
    margin-top: 6px;
    font-size: 13px;
}

.tongji-biaoqian {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
}

.shijian-ka {
    max-width: 880px;
}

.shijian-toubu {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.shijian-biaoti {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
}

.huanjie-mingcheng {
    font-size: 15px;
    font-weight: 600;
    color: var(--sy-zhuzi);
}

.shijian-zhaiyao {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
    margin-top: 6px;
    font-size: 13px;
    color: var(--sy-cizi);
}

.shijian-beizhu {
    margin-top: 6px;
    font-size: 13px;
    color: var(--sy-cizi);
}

.shijian-danzheng {
    margin-top: 6px;
    font-size: 13px;
    color: #b88230;
}

.shangchuan-tubiao {
    font-size: 40px;
    color: #b3b8c2;
}

.shangchuan-wenben {
    margin-top: 8px;
    font-size: 14px;
}

.shangchuan-tishi {
    margin-top: 4px;
    font-size: 12px;
    color: var(--sy-cizi);
}

.heyan-shuru {
    margin-bottom: 12px;
    max-width: 420px;
}

.jieguo-hang {
    margin-top: 4px;
    font-size: 12px;
    line-height: 1.7;
    word-break: break-all;
}
</style>
