<script setup lang="ts">
import { computed } from 'vue';
import { StarOutline, Star, LocationOutline, CashOutline, BusinessOutline } from '@vicons/ionicons5';
import { useLocalStorage } from '@/hooks/useLocalStorage';
import { useCompanyStore } from '@/stores/company';
import { usePositionStore } from '@/stores/position';
import { InterviewStage } from '@/types/enums';
import { storageKeys } from '@/utils/storage';

interface OfferIntent {
  [positionId: string]: number;
}

const positionStore = usePositionStore();
const companyStore = useCompanyStore();
const offerIntent = useLocalStorage<OfferIntent>(storageKeys.offerIntent, {});

const offerPositions = computed(() => {
  return positionStore.positions.filter((p) => p.stage === InterviewStage.Offer);
});

const offerCards = computed(() => {
  return offerPositions.value.map((position) => {
    const company = companyStore.findCompany(position.companyId);
    return {
      position,
      company,
      intent: offerIntent.value[position.id] || 0
    };
  });
});

const sortedOfferCards = computed(() => {
  return [...offerCards.value].sort((a, b) => b.intent - a.intent);
});

function setIntent(positionId: string, rating: number): void {
  offerIntent.value = {
    ...offerIntent.value,
    [positionId]: rating
  };
}

function getIntentLabel(rating: number): string {
  const labels = ['未标记', '一般', '可以考虑', '比较心仪', '非常想去', '梦想Offer'];
  return labels[rating] || '未标记';
}
</script>

<template>
  <section class="page offer-compare-page">
    <header class="page-header">
      <div>
        <p class="page-kicker">OFFER COMPARISON</p>
        <h1 class="page-title">Offer 横向对比</h1>
        <p class="page-subtitle">
          把所有 Offer 阶段的职位并排呈现，直观对比公司、薪资和地点。点击星星标记意向度，数据保存在本地。
        </p>
      </div>
      <div class="intent-legend">
        <span class="legend-title">意向度：</span>
        <span class="legend-item">⭐ 一般</span>
        <span class="legend-item">⭐⭐ 可以考虑</span>
        <span class="legend-item">⭐⭐⭐ 比较心仪</span>
        <span class="legend-item">⭐⭐⭐⭐ 非常想去</span>
        <span class="legend-item">⭐⭐⭐⭐⭐ 梦想Offer</span>
      </div>
    </header>

    <div v-if="sortedOfferCards.length === 0" class="empty-state">
      <p>暂无 Offer 阶段的职位。</p>
      <p>当有职位推进到 Offer 阶段后，会自动出现在这里。</p>
    </div>

    <div v-else class="offer-grid">
      <article v-for="card in sortedOfferCards" :key="card.position.id" class="offer-card surface">
        <header class="offer-card-header">
          <div class="company-info" v-if="card.company">
            <img :src="card.company.logoUrl" :alt="card.company.name" class="company-logo" />
            <div>
              <h3 class="company-name">{{ card.company.name }}</h3>
              <p class="company-meta">
                <span>{{ card.company.industry }}</span>
                <span class="dot">·</span>
                <span>{{ card.company.size }}</span>
              </p>
            </div>
          </div>
          <div class="company-info" v-else>
            <div class="company-logo placeholder">
              <n-icon :component="BusinessOutline" />
            </div>
            <div>
              <h3 class="company-name">未关联公司</h3>
              <p class="company-meta">—</p>
            </div>
          </div>
        </header>

        <div class="position-title">{{ card.position.title }}</div>

        <div class="info-row">
          <div class="info-item">
            <n-icon :component="CashOutline" class="info-icon" />
            <div>
              <span class="info-label">薪资范围</span>
              <span class="info-value salary">{{ card.position.salaryRange }}</span>
            </div>
          </div>
        </div>

        <div class="info-row">
          <div class="info-item">
            <n-icon :component="LocationOutline" class="info-icon" />
            <div>
              <span class="info-label">工作地点</span>
              <span class="info-value">{{ card.position.location }}</span>
            </div>
          </div>
        </div>

        <div class="info-row" v-if="card.position.source">
          <div class="info-item">
            <n-icon :component="BusinessOutline" class="info-icon" />
            <div>
              <span class="info-label">投递渠道</span>
              <span class="info-value">{{ card.position.source }}</span>
            </div>
          </div>
        </div>

        <div class="divider"></div>

        <div class="intent-section">
          <span class="intent-label">意向度</span>
          <div class="star-rating">
            <button
              v-for="i in 5"
              :key="i"
              class="star-btn"
              :class="{ active: i <= card.intent }"
              @click="setIntent(card.position.id, i === card.intent ? 0 : i)"
              :aria-label="`设置${i}星意向度`"
            >
              <n-icon :component="i <= card.intent ? Star : StarOutline" :size="22" />
            </button>
          </div>
          <span class="intent-text">{{ getIntentLabel(card.intent) }}</span>
        </div>

        <footer class="offer-card-footer">
          <span class="apply-date">投递于 {{ card.position.appliedDate }}</span>
        </footer>
      </article>
    </div>

    <div v-if="sortedOfferCards.length > 0" class="compare-summary">
      <div class="summary-card surface">
        <h3>对比小结</h3>
        <p>共 <strong>{{ sortedOfferCards.length }}</strong> 个 Offer 在比较中</p>
        <p v-if="sortedOfferCards.some((c) => c.intent > 0)">
          已标记意向度：<strong>{{ sortedOfferCards.filter((c) => c.intent > 0).length }}</strong> 个
        </p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.offer-compare-page {
  width: min(100%, var(--content-max));
  margin: 0 auto;
}

.intent-legend {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
  color: var(--text-muted);
  font-size: 13px;
}

.legend-title {
  color: var(--text-main);
  font-weight: 600;
}

.legend-item {
  padding: 4px 10px;
  background: var(--panel-muted);
  border-radius: var(--radius-sm);
}

.offer-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 16px;
}

.offer-card {
  display: flex;
  flex-direction: column;
  padding: 20px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.offer-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 24px 56px rgb(58 47 31 / 18%);
}

.offer-card-header {
  margin-bottom: 14px;
}

.company-info {
  display: flex;
  align-items: center;
  gap: 12px;
}

.company-logo {
  width: 48px;
  height: 48px;
  border-radius: var(--radius-md);
  object-fit: cover;
  background: var(--panel-muted);
}

.company-logo.placeholder {
  display: grid;
  place-items: center;
  color: var(--text-muted);
  background: var(--panel-muted);
}

.company-name {
  margin: 0;
  color: var(--text-strong);
  font-size: 18px;
  font-weight: 700;
}

.company-meta {
  margin: 4px 0 0;
  color: var(--text-muted);
  font-size: 13px;
}

.company-meta .dot {
  margin: 0 6px;
}

.position-title {
  margin-bottom: 16px;
  color: var(--text-strong);
  font-size: 20px;
  font-weight: 700;
  line-height: 1.3;
}

.info-row {
  margin-bottom: 12px;
}

.info-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.info-icon {
  flex-shrink: 0;
  margin-top: 2px;
  color: var(--brand);
  font-size: 18px;
}

.info-label {
  display: block;
  color: var(--text-muted);
  font-size: 12px;
  line-height: 1.4;
}

.info-value {
  display: block;
  margin-top: 2px;
  color: var(--text-main);
  font-size: 15px;
  font-weight: 500;
}

.info-value.salary {
  color: var(--accent-amber);
  font-weight: 700;
}

.divider {
  height: 1px;
  margin: 16px 0;
  background: var(--line-soft);
}

.intent-section {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.intent-label {
  color: var(--text-muted);
  font-size: 13px;
  font-weight: 500;
}

.star-rating {
  display: flex;
  gap: 2px;
}

.star-btn {
  display: grid;
  place-items: center;
  padding: 4px;
  color: var(--line-strong);
  background: transparent;
  border: none;
  cursor: pointer;
  transition: transform 0.15s ease, color 0.15s ease;
}

.star-btn:hover {
  transform: scale(1.15);
}

.star-btn.active {
  color: var(--accent-amber);
}

.intent-text {
  margin-left: auto;
  color: var(--text-muted);
  font-size: 12px;
}

.offer-card-footer {
  margin-top: auto;
  padding-top: 14px;
}

.apply-date {
  color: var(--text-muted);
  font-size: 12px;
}

.compare-summary {
  margin-top: 24px;
}

.summary-card {
  padding: 18px 22px;
}

.summary-card h3 {
  margin: 0 0 10px;
  color: var(--text-strong);
  font-size: 18px;
}

.summary-card p {
  margin: 6px 0;
  color: var(--text-main);
  font-size: 14px;
}

.summary-card strong {
  color: var(--brand);
  font-weight: 700;
}

@media (max-width: 640px) {
  .intent-legend {
    width: 100%;
  }

  .offer-grid {
    grid-template-columns: 1fr;
  }
}
</style>
