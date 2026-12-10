<template>
    <div class="news-page">
        <main class="news-shell">
            <section class="news-section" aria-labelledby="announcement-heading">
                <div class="section-heading">
                    <div>
                        <h2 id="announcement-heading">協會公告</h2>
                    </div>
                    <span class="news-count">共 {{ sortedNews.length }} 則消息</span>
                </div>

                <div v-if="loading" class="loading-state" aria-live="polite">
                    <div v-for="item in 3" :key="item" class="loading-row">
                        <span class="loading-date"></span>
                        <span class="loading-title"></span>
                    </div>
                </div>

                <div v-else-if="sortedNews.length" class="news-results">
                    <RouterLink v-if="featuredNews" :to="`/newsDetail/${featuredNews.id}`" class="featured-news">
                        <div class="featured-topline">
                            <span class="featured-badge"><i class="pi pi-sparkles"></i> 最新公告</span>
                            <time :datetime="featuredNews.announceDate">{{ formatDate(featuredNews.announceDate) }}</time>
                        </div>
                        <h3>{{ featuredNews.subject }}</h3>
                        <span class="featured-link">閱讀公告 <i class="pi pi-arrow-up-right"></i></span>
                        <span class="featured-decoration" aria-hidden="true"><i class="pi pi-heart-fill"></i></span>
                    </RouterLink>

                    <div v-if="archiveNews.length" class="archive-section">
                        <div class="archive-heading">
                            <h3>更多消息</h3>
                            <span>依公告日期排序</span>
                        </div>
                        <div class="news-list">
                            <RouterLink v-for="(item, index) in paginatedNews" :key="item.id ?? index"
                                :to="`/newsDetail/${item.id}`" class="news-item">
                                <time class="news-date" :datetime="item.announceDate">{{ formatDate(item.announceDate) }}</time>
                                <div class="news-item-copy">
                                    <span class="news-type">協會消息</span>
                                    <h4>{{ item.subject }}</h4>
                                </div>
                                <span class="news-arrow" aria-hidden="true"><i class="pi pi-arrow-right"></i></span>
                            </RouterLink>
                        </div>
                        <nav v-if="archivePageCount > 1" class="pagination" aria-label="消息分頁">
                            <button type="button" aria-label="上一頁" :disabled="currentPage === 1"
                                @click="currentPage--"><i class="pi pi-angle-left"></i></button>
                            <span>第 {{ currentPage }} / {{ archivePageCount }} 頁</span>
                            <button type="button" aria-label="下一頁" :disabled="currentPage === archivePageCount"
                                @click="currentPage++"><i class="pi pi-angle-right"></i></button>
                        </nav>
                    </div>
                </div>

                <div v-else class="empty-state">
                    <span class="empty-icon"><i class="pi pi-inbox"></i></span>
                    <h3>目前沒有最新消息</h3>
                    <p>有新的公告時，將會在這裡與您分享。</p>
                </div>
            </section>
        </main>
    </div>
</template>
<script setup lang="ts">
import { BulletinBoardItem } from '../interfaces/interface';
import { computed, onMounted, ref } from 'vue';
import { RouterLink } from 'vue-router';
import apiClient from '../request/request';
import dayjs from 'dayjs';

const loading = ref(false);
const data = ref<BulletinBoardItem[]>([]);
const currentPage = ref(1);
const pageSize = 5;
const sortedNews = computed(() => [...data.value].sort((a, b) => {
    const dateA = dayjs(a.announceDate).valueOf();
    const dateB = dayjs(b.announceDate).valueOf();
    if (Number.isNaN(dateA) || Number.isNaN(dateB)) return 0;
    return dateB - dateA;
}));
const featuredNews = computed(() => sortedNews.value[0]);
const archiveNews = computed(() => sortedNews.value.slice(1));
const archivePageCount = computed(() => Math.ceil(archiveNews.value.length / pageSize));
const paginatedNews = computed(() => {
    const start = (currentPage.value - 1) * pageSize;
    return archiveNews.value.slice(start, start + pageSize);
});

const formatDate = (value: string) => {
    const date = dayjs(value);
    return date.isValid() ? date.format('YYYY/MM/DD') : value;
};

const getBulletinBoard = async () => {
    loading.value = true;
    await apiClient.get('/api/bulletinBoard/getAll').then(res => {
        data.value = res.data;
        currentPage.value = 1;
    }).catch(err => console.error(err))
        .finally(() => loading.value = false);
};

onMounted(async () => {
    await getBulletinBoard();
});
</script>
<style scoped>
.news-page {
    box-sizing: border-box;
    flex: 1 0 auto;
    width: 100%;
    min-height: 100%;
    padding: clamp(24px, 3vw, 40px) 24px 80px;
    background: radial-gradient(ellipse at 92% 8%, rgba(255, 213, 74, 0.18), transparent 25%), #f6fafb;
}

.news-shell { width: min(100%, 1080px); margin: 0 auto; }
.news-section { margin-top: 0; }
.section-heading { display: flex; align-items: flex-end; justify-content: space-between; gap: 16px; margin-bottom: 24px; text-align: left; }
.section-heading h2 { margin: 0; color: #213b50; font-size: clamp(1.45rem, 3vw, 1.85rem); letter-spacing: 0.06em; }
.news-count, .archive-heading > span { color: #82919b; font-size: 0.9rem; }
.news-results { display: grid; gap: 30px; }
.featured-news {
    position: relative; display: flex; min-height: 235px; flex-direction: column; align-items: flex-start;
    justify-content: space-between; overflow: hidden; padding: clamp(25px, 4vw, 38px); border-radius: 22px;
    background: linear-gradient(120deg, #2fb5cd, #48c5d5 58%, #68d0d5); color: white; text-align: left;
    text-decoration: none; box-shadow: 0 16px 36px rgba(40, 155, 177, 0.18); transition: transform 180ms ease, box-shadow 180ms ease;
}
.featured-news:hover { transform: translateY(-3px); box-shadow: 0 20px 42px rgba(40, 155, 177, 0.24); }
.featured-topline { display: flex; width: 100%; align-items: center; justify-content: space-between; gap: 12px; color: rgba(255, 255, 255, 0.9); font-size: 0.88rem; }
.featured-badge { display: inline-flex; align-items: center; gap: 8px; padding: 7px 12px; border: 1px solid rgba(255, 255, 255, 0.38); border-radius: 999px; background: rgba(255, 255, 255, 0.16); font-weight: 700; }
.featured-news h3 { position: relative; z-index: 1; max-width: 760px; margin: 24px 0; font-size: clamp(1.3rem, 3vw, 2rem); line-height: 1.55; letter-spacing: 0.02em; }
.featured-link { display: inline-flex; align-items: center; gap: 10px; font-size: 0.95rem; font-weight: 700; }
.featured-decoration { position: absolute; right: 4%; bottom: -34%; color: rgba(255, 255, 255, 0.12); font-size: clamp(9rem, 20vw, 16rem); transform: rotate(-15deg); }
.archive-section { text-align: left; }
.archive-heading { display: flex; align-items: baseline; justify-content: space-between; gap: 12px; margin-bottom: 14px; }
.archive-heading h3 { margin: 0; color: #294254; font-size: 1.18rem; }
.news-list { overflow: hidden; border: 1px solid #e6eef0; border-radius: 18px; background: #fff; box-shadow: 0 8px 26px rgba(37, 71, 84, 0.045); }
.news-item { display: grid; grid-template-columns: 132px minmax(0, 1fr) 40px; align-items: center; gap: 22px; min-height: 102px; padding: 20px 26px; color: inherit; text-decoration: none; transition: background-color 160ms ease; }
.news-item + .news-item { border-top: 1px solid #edf1f2; }
.news-item:hover { background: #f1fbfc; }
.news-date { color: #328fa2; font-size: 0.93rem; font-weight: 700; white-space: nowrap; }
.news-item-copy { min-width: 0; }
.news-type { display: inline-block; margin-bottom: 6px; color: #a38a3b; font-size: 0.73rem; font-weight: 700; letter-spacing: 0.06em; }
.news-item h4 { display: -webkit-box; overflow: hidden; margin: 0; color: #344957; font-size: 1rem; font-weight: 650; line-height: 1.65; line-clamp: 2; -webkit-box-orient: vertical; -webkit-line-clamp: 2; }
.news-arrow { display: grid; width: 38px; height: 38px; place-items: center; border-radius: 50%; background: #eff9fa; color: #2b9db2; transition: transform 160ms ease, background-color 160ms ease; }
.news-item:hover .news-arrow { transform: translateX(3px); background: #dff4f7; }
.pagination { display: flex; align-items: center; justify-content: center; gap: 18px; padding-top: 22px; color: #71818b; font-size: 0.88rem; }
.pagination button { display: grid; width: 38px; height: 38px; place-items: center; border: 1px solid #dce9eb; border-radius: 50%; background: white; color: #278da2; cursor: pointer; }
.pagination button:disabled { color: #b7c2c7; cursor: not-allowed; }
.loading-state, .empty-state { padding: 24px; border: 1px solid #e6eef0; border-radius: 18px; background: white; }
.loading-row { display: flex; align-items: center; gap: 24px; padding: 20px 4px; }
.loading-row + .loading-row { border-top: 1px solid #edf1f2; }
.loading-date, .loading-title { height: 14px; border-radius: 8px; background: linear-gradient(90deg, #edf3f4 25%, #f7f9fa 50%, #edf3f4 75%); background-size: 200% 100%; animation: shimmer 1.4s ease infinite; }
.loading-date { width: 120px; flex: 0 0 auto; }
.loading-title { width: 65%; }
.empty-state { padding: 58px 24px; color: #778892; text-align: center; }
.empty-icon { display: grid; width: 58px; height: 58px; place-items: center; margin: 0 auto 16px; border-radius: 50%; background: #eaf8fa; color: #34a9bd; font-size: 1.5rem; }
.empty-state h3 { margin: 0 0 8px; color: #344957; }
.empty-state p { margin: 0; }
@keyframes shimmer { to { background-position: -200% 0; } }

@media (max-width: 640px) {
    .news-page { padding: 24px 16px 48px; }
    .featured-news { min-height: 220px; border-radius: 18px; }
    .news-item { grid-template-columns: minmax(0, 1fr) 34px; gap: 12px; padding: 18px; }
    .news-date { grid-column: 1; font-size: 0.82rem; }
    .news-item-copy { grid-column: 1; grid-row: 2; }
    .news-arrow { grid-column: 2; grid-row: 1 / span 2; width: 34px; height: 34px; }
    .section-heading { align-items: center; }
    .news-count { font-size: 0.78rem; white-space: nowrap; }
}

@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; scroll-behavior: auto !important; transition-duration: 0.01ms !important; }
}
</style>