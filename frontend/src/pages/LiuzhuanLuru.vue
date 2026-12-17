<script setup>
import { computed, onMounted, reactive, ref, shallowRef, watch } from 'vue'
import { ElMessage } from 'element-plus'
import { UploadFilled } from '@element-plus/icons-vue'
import { huoquShangpinLiebiao, chuangjianShangpinDangan } from '../api/shangpinApi.js'
import { huoquDanzhengLiebiao, shangchuanDanzhengWenjian, pinjieXiazaiDizhi } from '../api/danzhengApi.js'
import { tijiaoSuyuanShijian } from '../api/suyuanApi.js'
import { huanjieMingchengZidian, jueseXuanxiangLiebiao, syHuoquJuesePeizhi } from '../peizhi/jueseZidian.js'
import { syDuanHaxi, syGeshihuaShijian, syGeshihuaWenjianDaxiao } from '../gongju/syGeshihua.js'
import { syQuanwangShuaxinXinhao, syQuanwangShuaxinZhong } from '../gongju/syShuaxinTongzhi.js'

const dangqianYe = ref('shangpin')

// ---------- 商品建档 ----------
const shangpinLiebiao = ref([])
const shangpinJiazai = ref(false)
const chaxunMa = ref('')
const jianDangTijiaoZhong = ref(false)
const shangpinBiaodan = reactive({
    shangpinBianma: '',
    shangpinMingcheng: '',
    yuanchandi: '',
    guige: '',
    piciHao: '',
    suyuanMa: ''
})

async function jiazaiShangpin() {
    shangpinJiazai.value = true
    try {
        const jieguo = await huoquShangpinLiebiao(chaxunMa.value)
        shangpinLiebiao.value = jieguo.shuju || []
    } catch (err) {
        ElMessage.error(err.message)
    } finally {
        shangpinJiazai.value = false
    }
}

async function tijiaoJianDang() {
    if (!shangpinBiaodan.shangpinBianma.trim() || !shangpinBiaodan.shangpinMingcheng.trim()) {
        ElMessage.warning('商品编码与商品名称均为必填项')
        return
    }

    jianDangTijiaoZhong.value = true
    try {
        const jieguo = await chuangjianShangpinDangan(shangpinBiaodan)
        ElMessage.success(`建档成功，溯源码：${jieguo.shuju?.suyuanMa || ''}`)
        Object.assign(shangpinBiaodan, {
            shangpinBianma: '',
            shangpinMingcheng: '',
            yuanchandi: '',
            guige: '',
            piciHao: '',
            suyuanMa: ''
        })
        await jiazaiShangpin()
        await jiazaiDanzheng()
    } catch (err) {
        ElMessage.error(err.message)
    } finally {
        jianDangTijiaoZhong.value = false
    }
}

// ---------- 电子单证存证 ----------
const danzhengLiebiao = ref([])
const danzhengJiazai = ref(false)
const cunzhengWenjian = shallowRef(null)
const cunzhengTijiaoZhong = ref(false)

async function jiazaiDanzheng() {
    danzhengJiazai.value = true
    try {
        const jieguo = await huoquDanzhengLiebiao()
        danzhengLiebiao.value = jieguo.shuju || []
    } catch (err) {
        ElMessage.error(err.message)
    } finally {
        danzhengJiazai.value = false
    }
}

function xuanzeCunzhengWenjian(uploadFile) {
    cunzhengWenjian.value = uploadFile?.raw || null
}

async function tijiaoCunzheng() {
    if (!cunzhengWenjian.value) {
        ElMessage.warning('请先选择要存证的电子单证文件')
        return
    }

    cunzhengTijiaoZhong.value = true
    try {
        const jieguo = await shangchuanDanzhengWenjian(cunzhengWenjian.value)
        ElMessage.success(`存证成功，指纹：${syDuanHaxi(jieguo.shuju?.danzhengHash)}`)
        cunzhengWenjian.value = null
        await jiazaiDanzheng()
    } catch (err) {
        ElMessage.error(err.message)
    } finally {
        cunzhengTijiaoZhong.value = false
    }
}

// ---------- 流转事件上链 ----------
const liuzhuanBiaodan = reactive({
    caozuoJuese: 'gongyingshang',
    huanjie: 'chuchang_beian',
    suyuanMa: '',
    didian: '',
    beizhu: '',
    danzhengBianhao: '',
    danzhengMingcheng: '',
    danzhengHash: ''
})

const shangLianZhong = ref(false)
const shangLianJieguo = ref(null)

const keXuanHuanjie = computed(() => {
    const juese = syHuoquJuesePeizhi(liuzhuanBiaodan.caozuoJuese)
    return (juese?.yunxuHuanjie || []).map((bianhao) => ({
        bianhao,
        mingcheng: huanjieMingchengZidian[bianhao] || bianhao
    }))
})

const dangqianHuanjieWeizhi = computed(() => Object.keys(huanjieMingchengZidian).indexOf(liuzhuanBiaodan.huanjie))

function qiehuanJuese(jueseBiaoshi) {
    liuzhuanBiaodan.caozuoJuese = jueseBiaoshi
    const juese = syHuoquJuesePeizhi(jueseBiaoshi)
    const keXuan = juese?.yunxuHuanjie || []
    if (!keXuan.includes(liuzhuanBiaodan.huanjie)) {
        liuzhuanBiaodan.huanjie = keXuan[0] || ''
    }
    if (!liuzhuanBiaodan.didian) {
        liuzhuanBiaodan.didian = juese?.morenDidian || ''
    }
}

function xuanzeDanzheng(danzhengBianhao) {
    const danzheng = danzhengLiebiao.value.find((xiang) => xiang.danzhengBianhao === danzhengBianhao)
    liuzhuanBiaodan.danzhengMingcheng = danzheng?.danzhengMingcheng || ''
    liuzhuanBiaodan.danzhengHash = danzheng?.danzhengHash || ''
}

async function tijiaoShangLian() {
    if (!liuzhuanBiaodan.suyuanMa.trim()) {
        ElMessage.warning('请选择或输入溯源码')
        return
    }
    if (!liuzhuanBiaodan.didian.trim()) {
        ElMessage.warning('请填写发生地点')
        return
    }

    shangLianZhong.value = true
    shangLianJieguo.value = null
    try {
        const jieguo = await tijiaoSuyuanShijian({
            suyuanMa: liuzhuanBiaodan.suyuanMa.trim(),
            caozuoJuese: liuzhuanBiaodan.caozuoJuese,
            huanjie: liuzhuanBiaodan.huanjie,
            didian: liuzhuanBiaodan.didian.trim(),
            beizhu: liuzhuanBiaodan.beizhu.trim(),
            danzhengMingcheng: liuzhuanBiaodan.danzhengMingcheng,
            danzhengHash: liuzhuanBiaodan.danzhengHash
        })
        shangLianJieguo.value = jieguo
        ElMessage.success(jieguo.xiaoxi || '流转事件上链成功')
    } catch (err) {
        ElMessage.error(err.message)
    } finally {
        shangLianZhong.value = false
    }
}

// 初始化默认地点
liuzhuanBiaodan.didian = syHuoquJuesePeizhi('gongyingshang')?.morenDidian || ''

async function shuaxinQuanbu() {
    syQuanwangShuaxinZhong.value = true
    try {
        await Promise.all([jiazaiShangpin(), jiazaiDanzheng()])
    } finally {
        syQuanwangShuaxinZhong.value = false
    }
}

watch(syQuanwangShuaxinXinhao, shuaxinQuanbu)
onMounted(shuaxinQuanbu)
</script>

<template>
    <section class="sy-yemian">
        <div class="sy-yemiantoubu sy-jianju-xia">
            <div>
                <h1 class="sy-yemianbiaoti">跨境流转与存证</h1>
                <p class="sy-fubiaoti">先登记商品批次档案与电子单证，再按角色提交流转事件，由后端签名后路由上链</p>
            </div>
            <el-button :loading="shangpinJiazai || danzhengJiazai" @click="shuaxinQuanbu">刷新数据</el-button>
        </div>

        <el-tabs v-model="dangqianYe" class="sy-kapian suoyin-ye">
            <!-- 商品建档 -->
            <el-tab-pane label="① 商品批次建档" name="shangpin">
                <el-card shadow="never" class="sy-kapian sy-jianju-xia">
                    <template #header>
                        <div class="sy-mokuaitoubu">
                            <span class="sy-mokuaibiaoti">登记新的跨境商品批次</span>
                            <span class="mokuai-shuoming">溯源码留空时由后端自动生成并规避链上重号</span>
                        </div>
                    </template>

                    <el-form :inline="true" class="jianDang-biaodan">
                        <el-form-item label="商品编码">
                            <el-input v-model="shangpinBiaodan.shangpinBianma" placeholder="如 AUS-WINE-001" />
                        </el-form-item>
                        <el-form-item label="商品名称">
                            <el-input v-model="shangpinBiaodan.shangpinMingcheng" placeholder="如 澳洲赤霞珠干红葡萄酒" />
                        </el-form-item>
                        <el-form-item label="原产地">
                            <el-input v-model="shangpinBiaodan.yuanchandi" placeholder="默认 澳大利亚" />
                        </el-form-item>
                        <el-form-item label="规格">
                            <el-input v-model="shangpinBiaodan.guige" placeholder="默认 标准包装" />
                        </el-form-item>
                        <el-form-item label="批次号">
                            <el-input v-model="shangpinBiaodan.piciHao" placeholder="留空自动生成" />
                        </el-form-item>
                        <el-form-item label="溯源码">
                            <el-input v-model="shangpinBiaodan.suyuanMa" placeholder="留空自动生成" />
                        </el-form-item>
                        <el-form-item>
                            <el-button type="primary" :loading="jianDangTijiaoZhong" @click="tijiaoJianDang">
                                提交建档
                            </el-button>
                        </el-form-item>
                    </el-form>
                </el-card>

                <el-card shadow="never" class="sy-kapian sy-kapian-man">
                    <template #header>
                        <div class="sy-mokuaitoubu">
                            <span class="sy-mokuaibiaoti">商品档案列表</span>
                            <div class="shaixuan-qu">
                                <el-input
                                    v-model="chaxunMa"
                                    placeholder="按溯源码筛选"
                                    clearable
                                    class="shaixuan-shuru"
                                    @keyup.enter="jiazaiShangpin"
                                    @clear="jiazaiShangpin"
                                />
                                <el-button @click="jiazaiShangpin">查询</el-button>
                            </div>
                        </div>
                    </template>

                    <el-table :data="shangpinLiebiao" v-loading="shangpinJiazai" stripe class="sy-biaoge-man" empty-text="暂无商品档案">
                        <el-table-column prop="suyuanMa" label="溯源码" width="170">
                            <template #default="{ row }">
                                <el-tag type="warning" effect="plain">{{ row.suyuanMa }}</el-tag>
                            </template>
                        </el-table-column>
                        <el-table-column prop="shangpinBianma" label="商品编码" width="150" />
                        <el-table-column prop="shangpinMingcheng" label="商品名称" min-width="170" />
                        <el-table-column prop="yuanchandi" label="原产地" width="110" />
                        <el-table-column prop="guige" label="规格" width="120" />
                        <el-table-column prop="piciHao" label="批次号" min-width="160" show-overflow-tooltip />
                        <el-table-column label="建档时间" width="180">
                            <template #default="{ row }">{{ syGeshihuaShijian(row.chuangjianShijian) }}</template>
                        </el-table-column>
                    </el-table>
                </el-card>
            </el-tab-pane>

            <!-- 电子单证存证 -->
            <el-tab-pane label="② 电子单证存证" name="danzheng">
                <el-row :gutter="16">
                    <el-col :span="10">
                        <el-card shadow="never" class="sy-kapian">
                            <template #header>
                                <span class="sy-mokuaibiaoti">上传单证存证</span>
                            </template>

                            <el-upload
                                drag
                                :auto-upload="false"
                                :limit="1"
                                :on-change="xuanzeCunzhengWenjian"
                                :on-remove="() => (cunzhengWenjian = null)"
                            >
                                <el-icon class="shangchuan-tubiao"><UploadFilled /></el-icon>
                                <div class="shangchuan-wenben">拖拽单证文件到此处，或点击选择</div>
                                <div class="shangchuan-tishi">原件保存在后端 uploads/，仅 SHA-256 指纹参与上链</div>
                            </el-upload>

                            <el-button
                                type="primary"
                                class="sy-jianju-shang"
                                :loading="cunzhengTijiaoZhong"
                                @click="tijiaoCunzheng"
                            >
                                计算指纹并存证
                            </el-button>
                        </el-card>
                    </el-col>

                    <el-col :span="14">
                        <el-card shadow="never" class="sy-kapian sy-kapian-man">
                            <template #header>
                                <div class="sy-mokuaitoubu">
                                    <span class="sy-mokuaibiaoti">已存证单证</span>
                                    <span class="mokuai-shuoming">共 {{ danzhengLiebiao.length }} 个文件</span>
                                </div>
                            </template>

                            <el-table :data="danzhengLiebiao" v-loading="danzhengJiazai" stripe class="sy-biaoge-man" empty-text="暂无已存证单证">
                                <el-table-column prop="danzhengMingcheng" label="文件名称" min-width="160" show-overflow-tooltip />
                                <el-table-column label="大小" width="90" align="right">
                                    <template #default="{ row }">{{ syGeshihuaWenjianDaxiao(row.wenjianDaxiao) }}</template>
                                </el-table-column>
                                <el-table-column label="SHA-256" min-width="180">
                                    <template #default="{ row }">
                                        <span class="sy-dengkuan">{{ syDuanHaxi(row.danzhengHash) }}</span>
                                    </template>
                                </el-table-column>
                                <el-table-column label="存证时间" width="170">
                                    <template #default="{ row }">{{ syGeshihuaShijian(row.shangchuanShijian) }}</template>
                                </el-table-column>
                                <el-table-column label="操作" width="100" fixed="right">
                                    <template #default="{ row }">
                                        <el-link :href="pinjieXiazaiDizhi(row.danzhengBianhao)" target="_blank" type="primary">
                                            下载原件
                                        </el-link>
                                    </template>
                                </el-table-column>
                            </el-table>
                        </el-card>
                    </el-col>
                </el-row>
            </el-tab-pane>

            <!-- 流转事件上链 -->
            <el-tab-pane label="③ 流转事件上链" name="shangliian">
                <el-row :gutter="16">
                    <el-col :span="14">
                        <el-card shadow="never" class="sy-kapian">
                            <template #header>
                                <span class="sy-mokuaibiaoti">提交流转事件</span>
                            </template>

                            <el-form :model="liuzhuanBiaodan" label-width="96px">
                                <el-form-item label="操作角色">
                                    <el-radio-group
                                        :model-value="liuzhuanBiaodan.caozuoJuese"
                                        @update:model-value="qiehuanJuese"
                                    >
                                        <el-radio-button
                                            v-for="juese in jueseXuanxiangLiebiao"
                                            :key="juese.juese"
                                            :value="juese.juese"
                                        >
                                            {{ juese.mingcheng }}
                                        </el-radio-button>
                                    </el-radio-group>
                                </el-form-item>

                                <el-form-item label="流转环节">
                                    <el-select v-model="liuzhuanBiaodan.huanjie" class="quan-kuan">
                                        <el-option
                                            v-for="huanjie in keXuanHuanjie"
                                            :key="huanjie.bianhao"
                                            :label="huanjie.mingcheng"
                                            :value="huanjie.bianhao"
                                        />
                                    </el-select>
                                </el-form-item>

                                <el-form-item label="溯源码">
                                    <el-select
                                        v-model="liuzhuanBiaodan.suyuanMa"
                                        class="quan-kuan"
                                        filterable
                                        allow-create
                                        default-first-option
                                        placeholder="选择已建档商品或直接输入"
                                    >
                                        <el-option
                                            v-for="shangpin in shangpinLiebiao"
                                            :key="shangpin.suyuanMa"
                                            :label="`${shangpin.suyuanMa}｜${shangpin.shangpinMingcheng}`"
                                            :value="shangpin.suyuanMa"
                                        />
                                    </el-select>
                                </el-form-item>

                                <el-form-item label="发生地点">
                                    <el-input v-model="liuzhuanBiaodan.didian" placeholder="如 澳大利亚墨尔本工厂" />
                                </el-form-item>

                                <el-form-item label="关联单证">
                                    <el-select
                                        v-model="liuzhuanBiaodan.danzhengBianhao"
                                        class="quan-kuan"
                                        clearable
                                        placeholder="可选：选择已存证单证，自动带入指纹"
                                        @change="xuanzeDanzheng"
                                    >
                                        <el-option
                                            v-for="danzheng in danzhengLiebiao"
                                            :key="danzheng.danzhengBianhao"
                                            :label="`${danzheng.danzhengMingcheng}（${syDuanHaxi(danzheng.danzhengHash, 8, 6)}）`"
                                            :value="danzheng.danzhengBianhao"
                                        />
                                    </el-select>
                                </el-form-item>

                                <el-form-item v-if="liuzhuanBiaodan.danzhengHash" label="单证指纹">
                                    <span class="sy-dengkuan">{{ liuzhuanBiaodan.danzhengHash }}</span>
                                </el-form-item>

                                <el-form-item label="备注">
                                    <el-input v-model="liuzhuanBiaodan.beizhu" type="textarea" :rows="2" placeholder="可选" />
                                </el-form-item>

                                <el-form-item>
                                    <el-button type="primary" :loading="shangLianZhong" @click="tijiaoShangLian">
                                        签名并上链
                                    </el-button>
                                </el-form-item>
                            </el-form>

                            <el-alert
                                v-if="shangLianJieguo"
                                type="success"
                                show-icon
                                :closable="false"
                                :title="shangLianJieguo.xiaoxi"
                            >
                                <div class="jieguo-hang">
                                    上链节点：{{ shangLianJieguo.shanglianJiedian }}，
                                    区块高度：#{{ shangLianJieguo.qukuai?.index }}，
                                    出块时间：{{ syGeshihuaShijian(shangLianJieguo.qukuai?.timestamp) }}
                                </div>
                                <div class="jieguo-hang sy-dengkuan">区块哈希：{{ shangLianJieguo.qukuai?.hash }}</div>
                            </el-alert>
                        </el-card>
                    </el-col>

                    <el-col :span="10">
                        <el-card shadow="never" class="sy-kapian">
                            <template #header>
                                <span class="sy-mokuaibiaoti">跨境流转全流程</span>
                            </template>
                            <el-steps direction="vertical" :active="dangqianHuanjieWeizhi" finish-status="success">
                                <el-step
                                    v-for="(mingcheng, bianhao) in huanjieMingchengZidian"
                                    :key="bianhao"
                                    :title="mingcheng"
                                />
                            </el-steps>
                        </el-card>

                        <el-card shadow="never" class="sy-kapian sy-jianju-shang">
                            <template #header>
                                <span class="sy-mokuaibiaoti">角色权限</span>
                            </template>
                            <el-descriptions :column="1" size="small" border>
                                <el-descriptions-item
                                    v-for="juese in jueseXuanxiangLiebiao"
                                    :key="juese.juese"
                                    :label="juese.mingcheng"
                                >
                                    {{ juese.yunxuHuanjie.map((bianhao) => huanjieMingchengZidian[bianhao]).join('、') }}
                                </el-descriptions-item>
                            </el-descriptions>
                        </el-card>
                    </el-col>
                </el-row>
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

.mokuai-shuoming {
    font-size: 12px;
    color: var(--sy-cizi);
}

.shaixuan-qu {
    display: flex;
    gap: 8px;
}

.shaixuan-shuru {
    width: 200px;
}

.jianDang-biaodan {
    display: flex;
    flex-wrap: wrap;
    gap: 0 8px;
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

.quan-kuan {
    width: 100%;
}

.jieguo-hang {
    margin-top: 4px;
    font-size: 12px;
    line-height: 1.7;
    word-break: break-all;
}
</style>
