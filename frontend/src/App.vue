<script setup>
import Cebianlan from './components/Cebianlan.vue'
</script>

<template>
    <div class="zhuangti">
        <aside class="cebian-qu">
            <Cebianlan />
        </aside>

        <main class="zhuti-qu">
            <router-view v-slot="{ Component }">
                <transition name="sy-yemianqiehuan" mode="out-in">
                    <component :is="Component" />
                </transition>
            </router-view>
        </main>
    </div>
</template>

<style scoped>
.zhuangti {
    position: fixed;
    inset: 0;
    display: flex;
    width: 100%;
    overflow: hidden;
}

.cebian-qu {
    width: 232px;
    flex-shrink: 0;
    align-self: stretch;
    min-height: 0;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    background: var(--sy-cebianlan-boli);
    backdrop-filter: saturate(180%) blur(20px);
    border-right: 1px solid rgba(255, 255, 255, 0.06);
}

.zhuti-qu {
    flex: 1;
    min-width: 0;
    min-height: 0;
    padding: 20px 24px 24px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 16px;
}

/* 窄屏时侧边栏收成图标栏，避免内容被挤压 */
@media (max-width: 1024px) {
    .cebian-qu {
        width: 84px;
    }

    .zhuti-qu {
        padding: 14px 14px 18px;
    }
}
</style>
