<template>
    <div class="header">
        <!-- header area content -->
        <div class="content">
            <div class="banner">
                <router-link v-slot="{ navigate }" :to="'/'" custom>
                    <img src="/banner.png" class="large-banner" width="350px" @click="navigate" />
                    <img src="/banner.png" class="small-banner" width="200px" @click="navigate" />
                </router-link>
            </div>
            <div class="menu">
                <TabMenu :model="items">
                    <template #item="{ item, props }">
                        <router-link v-if="item.route" v-slot="{ href, navigate }" :to="item.route" custom>
                            <a :href="href" v-bind="props.action" @click="navigate">
                                <img src="/icon.png" style="width: 28px; margin-right: 10px;" />
                                <span v-bind="props.label">{{ item.label }}</span>
                            </a>
                        </router-link>
                    </template>
                </TabMenu>
                <Button type="button" icon="pi pi-bars" @click="toggle" aria-haspopup="true"
                    aria-controls="overlay_menu" aria-label="開啟導覽選單"
                    class="menu-toggle-btn p-button-icon-only"></Button>
                <Menu ref="popupMenu" id="overlay_menu" :model="items" :popup="true">
                    <template #item="{ item, props }">
                        <router-link v-if="item.route" v-slot="{ href, navigate }" :to="item.route" custom>
                            <a :href="href" v-bind="props.action" @click="navigate">
                                <span v-bind="props.label">{{ item.label }}</span>
                            </a>
                        </router-link>
                    </template>
                </Menu>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { jwtDecode } from "jwt-decode";
import { JwtPayload, MenuItem } from '../../interfaces/interface';
import { onMounted, ref, watch } from 'vue';
import { useRoute } from 'vue-router';
const items = ref<MenuItem[]>([
    { label: '關於我們', route: '/about' },
    { label: '最新消息', route: '/news' },
    { label: '經營團隊', route: '/manager' },
    { label: '活動資訊', route: '/activity' },
]);
const route = useRoute();
const popupMenu = ref();
const toggle = (event: any) => {
    popupMenu.value.toggle(event);
}
const authCheck = () => {
    const jwt = localStorage.getItem('jwt');
    if (jwt) {
        const payload = jwtDecode<JwtPayload>(jwt);
        if (payload.roles.includes('ROLE_ADMIN')) {
            if (!items.value.find(item => item.route === '/admin')) {
                items.value.push({ label: '後台管理', route: '/admin' });
            }
        } else {
            items.value = items.value.filter(item => item.route !== '/admin');
        }
    }
}
watch(
    () => route.fullPath,
    (newPath) => {
        console.log('route changed:', newPath);
        authCheck();
    },
    { immediate: true }
);
onMounted(() => authCheck);

</script>

<style scoped>
.header {
    position: relative;
    z-index: 10;
    min-height: 100px;
    background-color: #ffffff;
}

.content {
    display: flex;
    width: min(100% - 48px, 1600px);
    min-height: 100px;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
    margin: 0 auto;
}

.banner {
    display: flex;
    flex: 0 0 350px;
    align-items: center;
}

.large-banner {
    display: block;
    width: 100%;
    height: auto;
    cursor: pointer;
}

.small-banner {
    display: none;
    cursor: pointer;
}

.menu {
    display: flex;
    flex: 1 1 auto;
    min-width: 0;
    align-items: center;
    justify-content: flex-end;
}

.menu :deep(.p-tabmenu) {
    min-width: 0;
}

.menu :deep(.p-tabmenu-nav) {
    display: flex;
    flex-wrap: nowrap;
    justify-content: flex-end;
}

.menu :deep(.p-menuitem-link) {
    gap: 8px;
    padding: 14px clamp(8px, 1vw, 18px);
    white-space: nowrap;
    font-size: clamp(15px, 1.25vw, 20px);
}

.menu :deep(.p-menuitem-link img) {
    width: 22px !important;
    margin-right: 0 !important;
}

.p-button {
    display: none;
}

.p-button.p-button-icon-only .p-button-label {
    display: none !important;
}

.p-button.p-button-icon-only {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 35px;
    height: 35px;
}

.menu-toggle-btn {
    display: none !important;
}

@media (max-width: 1150px) {
    .header,
    .content {
        min-height: 76px;
    }

    .content {
        width: calc(100% - 40px);
        gap: 16px;
    }

    .large-banner {
        display: none;
    }

    .small-banner {
        display: block;
        width: min(200px, 44vw);
        height: auto;
    }

    .banner {
        flex: 0 1 200px;
        min-width: 0;
    }

    .menu {
        flex: 0 0 auto;
    }

    .menu :deep(.p-tabmenu) {
        display: none;
    }

    .menu-toggle-btn {
        display: flex !important;
        width: 42px;
        height: 42px;
        border-color: #28b5cc;
        background-color: #28b5cc;
    }
}

@media (max-width: 480px) {
    .content {
        width: calc(100% - 28px);
        gap: 10px;
    }

    .small-banner {
        width: min(180px, 48vw);
    }

    .menu-toggle-btn {
        width: 40px;
        height: 40px;
    }
}
</style>