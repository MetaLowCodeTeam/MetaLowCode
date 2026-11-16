<template>
    <div class="detail-tabs">
        <el-tabs v-model="activeName" class="demo-tabs" @tab-click="handleClick" :tab-position="publicSetting.detailTabsPosition || 'top'">
            <el-tab-pane
                v-for="(tab,tabInx) of tabs"
                :key="(tab?.entityName || 'tab') + '-' + tabInx"
                :label="tab.columnAliasName || tab.entityLabel"
                :name="tab.guid"
            >
            </el-tab-pane>
        </el-tabs>
        <span class="setting-tabs" @click="openDialog" v-if="$TOOL.checkRole('r6008')">
            <el-icon>
                <ElIconSetting />
            </el-icon>
        </span>
    </div>
    <DetailTabsSet
        ref="detailTabsSetRefs"
        :entityCode="detailDialog.entityCode"
        :entityName="detailDialog.entityName"
        :modelName="modelName"
        @confirm="confirm"
    />
</template>

<script setup>
import { inject, onBeforeUnmount, onMounted, ref, watch, watchEffect } from "vue";
import useCommonStore from "@/store/modules/common";
import { storeToRefs } from "pinia";
import http from "@/utils/request";
const { publicSetting } = storeToRefs(useCommonStore());
import DetailTabsSet from "./DetailTabsSet.vue";
const props = defineProps({
    cutTabIndex: { type: [String,Number], default: 0 },
    checkTabsFilter: { type: Object, default: () => {} },
    tabsConf: { type: Object, default: () => {} },
    // 默认第一个tab label
    defaultFirstTabLabel: { type: String, default: "" },
    modelName: { type: String, default: "" },
});
const emits = defineEmits(["update:modelValue", "tabChange","confirm"]);
const $TOOL = inject("$TOOL");
let detailDialog = ref({});
let tabs = ref();


// 详情数据
let detailData = ref({});

let activeName = ref("");
let myCheckTabsFilter = ref({});
let isUnmounted = ref(false);


// 初始化tab
const initTabs = async () => {
    let config = detailDialog.value.tab?.config;
   
    if (config) {
        config = JSON.parse(config);
        // console.log(config,'config')
        // 2025-06-03 新加的动态显示事件
        let sourceConfigColumn;
        // 动态事件处理前的原始页签配置，用于对齐页签过滤条件的下标
        let originConfigColumn;
        // console.log(sourceConfigColumn,'sourceConfigColumn')
        if(config.showEventCode) {
            let { showEventCode, column } = config;
            let newColumn = JSON.parse(JSON.stringify(column));
            originConfigColumn = newColumn;
            try {
                let tabShowEventCode = new Function('column', 'exposed', showEventCode)(
                    newColumn,
                    {
                        http,
                        isMobile: false,
                        detailData: detailData.value,
                    }
                );
                 // 判断是否是 Promise
                if (tabShowEventCode instanceof Promise) {
                    tabShowEventCode = await tabShowEventCode; // 等待异步结果
                }
                if(Array.isArray(tabShowEventCode)) {
                    sourceConfigColumn = tabShowEventCode;
                }else {
                    sourceConfigColumn = newColumn;  
                }
            } catch (error) {
                console.log(error,'error')
                sourceConfigColumn = newColumn;
            }
        }else {
            // 无动态事件时正常是数组，兼容极端情况下存成 { column: [] } 的历史数据
            sourceConfigColumn = Array.isArray(config) ? config : (config?.column || []);
            originConfigColumn = sourceConfigColumn;
        }
        // 原始配置 guid -> 下标，动态事件返回子集后仍能对齐过滤结果
        const originIndexMap = new Map();
        (originConfigColumn || []).forEach((el, inx) => {
            if (el && el.guid) {
                originIndexMap.set(el.guid, inx);
            }
        });
        tabs.value = [
            {
                entityLabel: props.defaultFirstTabLabel || "详情",
                entityName: "detail",
                guid: 'detail'
            },
        ];
        sourceConfigColumn.forEach((el,inx) => {
            const filterIndex = el && el.guid && originIndexMap.has(el.guid) ? originIndexMap.get(el.guid) : inx;
            if(myCheckTabsFilter.value[filterIndex] && !el.isCustomComponent){
                tabs.value.push(el);
            }
            if(el.isCustomComponent && el.pcShow){
                let entityName = "detail_custom_component";
                if (el.pcShow && el.mobileShow) {
                    entityName += "_all";
                } else {
                    entityName += "_pc";
                } 
                entityName += "_" + el.componentName
                el.entityName = entityName;
                tabs.value.push(el);
            }
        });
    }
    // 添加安全检查，确保tabs有数据
    if (!tabs.value || tabs.value.length === 0) {
        // 如果没有数据，设置默认值
        tabs.value = [
            {
                entityLabel: props.defaultFirstTabLabel || "详情",
                entityName: "detail",
                guid: 'detail'
            },
        ];
    }
    setActiveTabByIndex();
};

// 父组件刷新详情时会把当前页签索引重置为详情页签。
// 不能只依赖配置变化触发初始化，否则配置未变化时 el-tabs 会保留旧光标。
const setActiveTabByIndex = () => {
    if (!tabs.value?.length) return;

    let tabIndex = Number(props.cutTabIndex);
    if (!Number.isInteger(tabIndex) || tabIndex < 0 || tabIndex >= tabs.value.length) {
        tabIndex = 0;
    }
    activeName.value = tabs.value[tabIndex].guid;
};

// 防抖执行initTabs
const debouncedInitTabs = () => {
    if (initTabsTimer.value) {
        clearTimeout(initTabsTimer.value);
    }
    initTabsTimer.value = setTimeout(() => {
        if (!isUnmounted.value) {
            initTabs();
        }
    }, 100); // 100ms防抖
};

// 使用更精确的watch，只在真正需要时执行
let lastTabsConf = ref(null);
let lastCheckTabsFilter = ref(null);
// 防抖执行initTabs
let initTabsTimer = ref(null);

watch(
    [() => props.tabsConf, () => props.checkTabsFilter],
    ([newTabsConf, newCheckTabsFilter]) => {
        if (isUnmounted.value) return;
        // 检查是否真的发生了变化
        const tabsConfChanged = JSON.stringify(newTabsConf) !== JSON.stringify(lastTabsConf.value);
        const checkTabsFilterChanged = JSON.stringify(newCheckTabsFilter) !== JSON.stringify(lastCheckTabsFilter.value);
        
        if (tabsConfChanged || checkTabsFilterChanged) {
            lastTabsConf.value = JSON.parse(JSON.stringify(newTabsConf));
            lastCheckTabsFilter.value = JSON.parse(JSON.stringify(newCheckTabsFilter));
            
            detailDialog.value = newTabsConf;
            myCheckTabsFilter.value = newCheckTabsFilter || {};
            debouncedInitTabs(); // 使用防抖执行
        }
    },
    { immediate: true, deep: true }
);

watch(
    () => props.cutTabIndex,
    () => {
        setActiveTabByIndex();
    },
    { immediate: true }
);

onBeforeUnmount(() => {
    isUnmounted.value = true;
    if (initTabsTimer.value) {
        clearTimeout(initTabsTimer.value);
        initTabsTimer.value = null;
    }
});

// watchEffect(() => {
//     detailDialog.value = props.tabsConf;
//     myCheckTabsFilter.value = props.checkTabsFilter || {};
//     initTabs();
// })

// 打开显示项设置
let detailTabsSetRefs = ref("");
const openDialog = () => {
    detailTabsSetRefs.value.openDialog(detailDialog.value.tab);
};

const handleClick = (e) => {
    emits("tabChange", e);
};

const confirm = (e) => {
    detailDialog.value.tab = e;
    emits("update:modelValue", detailDialog.value);
    emits('confirm')
};



// 设置相关数据
const setTabsData = (data) => {
    detailData.value = data;
}

defineExpose({
    setTabsData,
})

</script>
<style lang='scss' scoped>
.detail-tabs {
    position: relative;
    :deep(.el-tabs__nav-wrap) {
        padding-right: 40px; 
        .el-tabs__nav-next {
            right: 20px;
        }
    }
    .setting-tabs {
        cursor: pointer;
        font-size: 16px;
        position: absolute;
        top: 12px;
        right: 0;
        display: block;
        &:hover {
            color: var(--el-color-primary);
        }
    }
}
</style>
