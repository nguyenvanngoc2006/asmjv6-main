<template>
  <div class="admin-stats-page p-4 p-md-5 custom-scrollbar animate__animated animate__fadeIn">
    
    <div class="d-flex justify-content-between align-items-center mb-5 flex-wrap gap-4 border-bottom-gold pb-4">
      <div class="d-flex align-items-center">
        <div class="royal-logo-circle me-3 shadow-sm d-flex align-items-center justify-content-center">
          <i class="bi bi-graph-up-arrow gold-text fs-4"></i>
        </div>
        <div>
          <h2 class="luxury-title mb-0">BÁO CÁO <span class="gold-text-gradient">KINH DOANH</span></h2>
          <p class="text-muted small mb-0 fw-bold letter-spacing-2 system-font mt-1" style="font-size: 11px;">HỆ THỐNG ĐIỀU HÀNH GOLDEN EMPIRE</p>
        </div>
      </div>
    </div>

    <div class="row g-4 mb-5 system-font">
      
      <div class="col-md-6 col-xl-3 animate__animated animate__zoomIn">
        <div class="card luxury-stat-card card-dark-gold h-100 border-0 shadow-lg">
          <div class="card-body p-4 d-flex flex-column justify-content-between position-relative overflow-hidden">
            <div class="card-bg-icon"><i class="bi bi-wallet2"></i></div>
            <div class="z-1">
              <h6 class="text-uppercase small fw-bold letter-spacing-1 text-gold-light mb-1">Tổng doanh thu</h6>
              <small class="text-white-50 letter-spacing-1" style="font-size: 10px;">Tích lũy toàn hệ thống</small>
            </div>
            <h3 class="fw-bold luxury-title text-white mt-4 mb-0 fs-2">{{ formatPrice(stats.totalRevenue) }}</h3>
          </div>
        </div>
      </div>

      <div class="col-md-6 col-xl-3 animate__animated animate__zoomIn" style="animation-delay: 0.1s;">
        <div class="card luxury-stat-card bg-white h-100 border-0 shadow-sm">
          <div class="card-body p-4 d-flex flex-column justify-content-between position-relative overflow-hidden">
            <div class="card-bg-icon text-muted opacity-10"><i class="bi bi-cart-check"></i></div>
            <div class="z-1">
              <h6 class="text-muted text-uppercase small fw-bold letter-spacing-1 mb-1">Giao dịch thành công</h6>
              <small class="text-success fw-bold letter-spacing-1" style="font-size: 10px;"><i class="bi bi-check2-all me-1"></i> Đã giao & Thanh toán</small>
            </div>
            <h3 class="fw-bold text-dark luxury-title mt-4 mb-0 fs-2">{{ stats.successfulOrders || 0 }} <span class="fs-6 fw-normal text-muted system-font">đơn</span></h3>
          </div>
        </div>
      </div>

      <div class="col-md-6 col-xl-3 animate__animated animate__zoomIn" style="animation-delay: 0.2s;">
        <div class="card luxury-stat-card bg-white h-100 border-0 shadow-sm">
          <div class="card-body p-4 d-flex flex-column justify-content-between position-relative overflow-hidden">
            <div class="card-bg-icon text-muted opacity-10"><i class="bi bi-box-seam"></i></div>
            <div class="z-1">
              <h6 class="text-muted text-uppercase small fw-bold letter-spacing-1 mb-1">Tổng tồn kho</h6>
              <small class="gold-text fw-bold letter-spacing-1" style="font-size: 10px;"><i class="bi bi-box-seam me-1"></i> Sẵn sàng phục vụ</small>
            </div>
            <h3 class="fw-bold text-dark luxury-title mt-4 mb-0 fs-2">{{ stats.totalStock || 0 }} <span class="fs-6 fw-normal text-muted system-font">SP</span></h3>
          </div>
        </div>
      </div>

      <div class="col-md-6 col-xl-3 animate__animated animate__zoomIn" style="animation-delay: 0.3s;">
        <div class="card luxury-stat-card bg-white h-100 border-0 shadow-sm">
          <div class="card-body p-4 d-flex flex-column justify-content-between position-relative overflow-hidden">
            <div class="card-bg-icon text-muted opacity-10"><i class="bi bi-person-plus"></i></div>
            <div class="z-1">
              <h6 class="text-muted text-uppercase small fw-bold letter-spacing-1 mb-1">Khách hàng mới</h6>
              <small class="text-primary fw-bold letter-spacing-1" style="font-size: 10px;"><i class="bi bi-person-plus me-1"></i> Đăng ký trong ngày</small>
            </div>
            <h3 class="fw-bold text-dark luxury-title mt-4 mb-0 fs-2">{{ stats.newCustomersToday || 0 }} <span class="fs-6 fw-normal text-muted system-font">người</span></h3>
          </div>
        </div>
      </div>
    </div>

    <div class="row g-4 mb-5 system-font">
      
      <div class="col-xl-8 animate__animated animate__fadeInUp">
        <div class="card border-0 shadow-sm rounded-4 h-100 bg-white">
          <div class="card-header bg-transparent py-4 px-4 border-bottom border-gold-subtle d-flex align-items-center">
            <div class="icon-circle bg-fdf me-3"><i class="bi bi-bar-chart-line-fill gold-text fs-5"></i></div>
            <h6 class="fw-bold mb-0 text-uppercase letter-spacing-1 text-dark">Biểu đồ doanh thu năm {{ currentYear }}</h6>
          </div>
          <div class="card-body p-4">
            <div style="height: 380px;" v-if="!isLoading">
              <canvas id="revenueChart"></canvas>
            </div>
            <div v-else class="d-flex justify-content-center align-items-center h-100 flex-column text-muted">
              <div class="spinner-royal mb-3"></div>
              <span class="text-uppercase letter-spacing-1 small fw-bold">Đang vẽ biểu đồ...</span>
            </div>
          </div>
        </div>
      </div>

      <div class="col-xl-4 animate__animated animate__fadeInUp" style="animation-delay: 0.1s;">
        <div class="card border-0 shadow-sm rounded-4 h-100 bg-white overflow-hidden">
          <div class="card-header bg-transparent py-4 px-4 border-bottom border-gold-subtle d-flex align-items-center">
            <div class="icon-circle bg-fdf me-3"><i class="bi bi-award-fill gold-text fs-5"></i></div>
            <h6 class="fw-bold mb-0 text-uppercase letter-spacing-1 text-dark">Top Tuyệt tác giá trị</h6>
          </div>
          
          <div class="card-body p-0 custom-scrollbar overflow-auto" style="max-height: 420px;">
            <ul class="list-group list-group-flush" v-if="stats.topProducts && stats.topProducts.length > 0">
              <li v-for="(p, index) in stats.topProducts" :key="p.id" class="list-group-item border-0 border-bottom border-dashed px-4 py-3 d-flex justify-content-between align-items-center list-item-hover">
                <div class="d-flex align-items-center">
                  <span class="badge-rank me-3 shadow-sm" 
                        :class="index === 0 ? 'rank-1' : (index === 1 ? 'rank-2' : (index === 2 ? 'rank-3' : 'rank-other'))">
                    {{ index + 1 }}
                  </span>
                  <div>
                    <span class="fw-bold d-block text-truncate text-dark system-font mb-1" style="max-width: 150px; font-size: 13px;">{{ p.name }}</span>
                    <small class="text-muted text-uppercase fw-bold letter-spacing-1" style="font-size: 9px;">{{ p.brand }}</small>
                  </div>
                </div>
                <span class="fw-bold gold-text letter-spacing-1 fs-6" style="white-space: nowrap;">{{ formatPrice(p.price) }}</span>
              </li>
            </ul>

            <div v-else class="text-center text-muted d-flex flex-column align-items-center justify-content-center fst-italic h-100 py-5">
              <i class="bi bi-inbox display-4 opacity-25 mb-3 gold-text"></i>
              <p class="mb-0 small letter-spacing-1 fw-medium">Chưa có dữ liệu tuyệt tác.</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="row g-4 mb-5 system-font">
      
      <div class="col-lg-12 col-xl-6 animate__animated animate__fadeInUp" style="animation-delay: 0.2s;">
        <div class="card border-0 shadow-sm rounded-4 overflow-hidden bg-white h-100">
          <div class="card-header bg-transparent py-4 px-4 border-bottom border-gold-subtle d-flex align-items-center">
            <div class="icon-circle bg-fdf me-3"><i class="bi bi-pie-chart-fill gold-text fs-5"></i></div>
            <h6 class="fw-bold mb-0 text-uppercase letter-spacing-1 text-dark">Tỷ trọng Phân loại</h6>
          </div>
          <div class="table-responsive px-2 pb-2">
            <table class="table luxury-card-table align-middle mb-0">
              <thead>
                <tr>
                  <th class="ps-4">BỘ SƯU TẬP</th>
                  <th class="text-center">SỐ LƯỢNG BÁN</th>
                  <th class="text-end pe-4">TỔNG SINH LỜI</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(row, index) in stats.categoryStats" :key="index" class="product-row">
                  <td class="ps-4 py-3 fw-bold text-dark system-font fs-6">{{ row[0] }}</td>
                  <td class="text-center py-3">
                    <span class="status-pill bg-marble-light m-0"><strong class="gold-text fs-6 me-1">{{ row[2] }}</strong> sản phẩm</span>
                  </td>
                  <td class="text-end pe-4 py-3 fw-bold gold-text fs-5 luxury-title">{{ formatPrice(row[1]) }}</td>
                </tr>
                <tr v-if="!stats.categoryStats || stats.categoryStats.length === 0">
                  <td colspan="3" class="text-center py-5 text-muted fst-italic fw-medium border-0">Chưa ghi nhận dữ liệu phân loại.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <div class="col-lg-12 col-xl-6 animate__animated animate__fadeInUp" style="animation-delay: 0.3s;">
        <div class="card border-0 shadow-sm rounded-4 overflow-hidden bg-white h-100">
          <div class="card-header bg-transparent py-4 px-4 border-bottom border-gold-subtle d-flex justify-content-between align-items-center">
            <div class="d-flex align-items-center">
              <div class="icon-circle bg-fdf me-3"><i class="bi bi-star-fill gold-text fs-5"></i></div>
              <h6 class="fw-bold mb-0 text-uppercase letter-spacing-1 text-dark">Top 10 Đối tác VIP</h6>
            </div>
            <span class="badge-vip shadow-sm"><i class="bi bi-gem me-1"></i>Chi tiêu cao nhất</span>
          </div>
          <div class="table-responsive px-2 pb-2">
            <table class="table luxury-card-table align-middle mb-0">
              <thead>
                <tr>
                  <th class="ps-4" style="width: 60px;">RANK</th>
                  <th>KHÁCH HÀNG</th>
                  <th class="text-end pe-4">LŨY KẾ MUA HÀNG</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(row, i) in stats.vipCustomers" :key="i" class="product-row">
                  <td class="ps-4 py-3">
                    <span class="badge-rank shadow-sm d-flex align-items-center justify-content-center mx-auto"
                          :class="i === 0 ? 'rank-1' : (i === 1 ? 'rank-2' : (i === 2 ? 'rank-3' : 'rank-other'))">
                      {{ i + 1 }}
                    </span>
                  </td>
                  <td class="py-3">
                    <div class="d-flex flex-column">
                      <span class="fw-bold text-dark system-font fs-6 mb-1">{{ row[0] }}</span>
                      <span class="text-muted extra-small fw-bold letter-spacing-1">GD CUỐI: {{ formatDate(row[3]) }}</span>
                    </div>
                  </td>
                  <td class="text-end pe-4 py-3 fw-bold text-danger fs-5 luxury-title">{{ formatPrice(row[1]) }}</td>
                </tr>
                <tr v-if="!stats.vipCustomers || stats.vipCustomers.length === 0">
                  <td colspan="3" class="text-center py-5 text-muted fst-italic fw-medium border-0">Chưa ghi nhận khách hàng VIP.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>

    </div>

  </div>
</template>

<script setup lang="ts">
// GIỮ NGUYÊN 100% SCRIPT CỦA BẠN, KHÔNG SỬA ĐỔI BẤT KỲ LOGIC NÀO
import { ref, onMounted, nextTick } from 'vue';
import api from '@/api/index';
import Chart from 'chart.js/auto';

const isLoading = ref(true);
const currentYear = new Date().getFullYear();

interface TopProduct {
  id: number;
  name: string;
  brand: string;
  price: number;
  imageUrl?: string;
}

interface StatsData {
  totalRevenue: number;
  successfulOrders: number;
  totalStock: number;
  newCustomersToday: number;
  chartData: number[];
  topProducts: TopProduct[]; 
  categoryStats: any[];
  vipCustomers: any[];
}

const stats = ref<StatsData>({
  totalRevenue: 0,
  successfulOrders: 0,
  totalStock: 0,
  newCustomersToday: 0,
  chartData: [],
  topProducts: [],
  categoryStats: [],
  vipCustomers: []
});

const fetchStats = async () => {
  isLoading.value = true;
  try {
    const res = await api.get('/admin/dashboard-stats');
    stats.value = res.data;
  } catch (error) {
    console.error("Lỗi khi tải dữ liệu thống kê:", error);
  } finally {
    isLoading.value = false;
  }
};

const formatPrice = (val: number | undefined | null) => {
  if (val === undefined || val === null) return '0 ₫';
  return new Intl.NumberFormat('vi-VN').format(val) + ' ₫';
};

const formatDate = (dateString: string | null) => {
  if (!dateString) return '';
  const date = new Date(dateString);
  const day = String(date.getDate()).padStart(2, '0');
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const year = date.getFullYear();
  const hours = String(date.getHours()).padStart(2, '0');
  const minutes = String(date.getMinutes()).padStart(2, '0');
  return `${day}/${month}/${year} ${hours}:${minutes}`;
};

const initChart = (chartData: number[]) => {
  const ctx = document.getElementById('revenueChart') as HTMLCanvasElement;
  if (!ctx) return;

  new Chart(ctx, {
    type: 'bar',
    data: {
      labels: ['T1', 'T2', 'T3', 'T4', 'T5', 'T6', 'T7', 'T8', 'T9', 'T10', 'T11', 'T12'],
      datasets: [{
        label: 'Doanh thu (VNĐ)',
        data: chartData,
        backgroundColor: 'rgba(212, 175, 55, 0.85)', // Tăng độ đậm màu Vàng
        hoverBackgroundColor: 'rgba(212, 175, 55, 1)',
        borderColor: '#B38728',
        borderWidth: 1,
        borderRadius: 4, // Bo tròn các cột biểu đồ
        barPercentage: 0.5,
      }]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { display: false },
        tooltip: {
          backgroundColor: 'rgba(26, 26, 26, 0.95)',
          titleFont: { family: "'Montserrat', sans-serif", size: 13, weight: 'bold' },
          bodyFont: { family: "'Montserrat', sans-serif", size: 14 },
          padding: 12,
          borderColor: '#D4AF37',
          borderWidth: 1,
          callbacks: {
            label: (context) => {
              if (context.parsed.y !== null) {
                return ' ' + new Intl.NumberFormat('vi-VN').format(context.parsed.y) + ' ₫';
              }
              return '';
            }
          }
        }
      },
      scales: {
        x: {
          grid: { display: false },
          ticks: { font: { family: "'Montserrat', sans-serif", weight: 'bold' }, color: '#888' }
        },
        y: {
          beginAtZero: true,
          grid: { color: '#f0f0f0', tickLength: 0 }, // Đổi màu grid lưới cho sáng sủa
          border: { display: false },
          ticks: {
            font: { family: "'Montserrat', sans-serif", weight: 'bold' },
            color: '#aaa',
            padding: 10,
            callback: (value) => {
              if (Number(value) >= 1000000000) return (Number(value) / 1000000000) + ' Tỷ';
              if (Number(value) >= 1000000) return (Number(value) / 1000000) + ' Tr';
              return new Intl.NumberFormat('vi-VN').format(Number(value));
            }
          }
        }
      }
    }
  });
};

onMounted(async () => {
  await fetchStats();
  await nextTick();
  if (stats.value.chartData && stats.value.chartData.length > 0) {
    initChart(stats.value.chartData);
  }
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   BẠCH KIM SANG TRỌNG (WHITE MARBLE & GOLD)
========================================== */
.admin-stats-page {
  background-color: #fdfaf5; /* Nền kem nhạt quý tộc */
  min-height: 100vh;
}

/* ĐỒNG BỘ FONT CHỮ */
.luxury-title { font-family: 'Cinzel', serif; }
.system-font { font-family: 'Montserrat', sans-serif; }

.gold-text-gradient {
  background: linear-gradient(135deg, #B38728 0%, #D4AF37 50%, #AA771C 100%);
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.gold-text { color: #B38728 !important; }
.text-gold-light { color: #fbf5b7 !important; }
.border-bottom-gold { border-bottom: 2px solid rgba(179, 135, 40, 0.15); }
.border-gold-subtle { border-color: rgba(179, 135, 40, 0.2) !important; }
.border-dashed { border-bottom: 1px dashed #e0e0e0 !important; }
.letter-spacing-1 { letter-spacing: 1px; }
.letter-spacing-2 { letter-spacing: 2px; }
.extra-small { font-size: 10px; }

/* HEADER ICON */
.royal-logo-circle {
  width: 45px; height: 45px; border: 2px solid #D4AF37;
  border-radius: 50%; background: #fff;
}
.icon-circle { 
  width: 40px; height: 40px; border-radius: 50%; display: flex; 
  justify-content: center; align-items: center; border: 1px solid #eee;
}

/* Các nền tảng */
.bg-fdf { background: #fdfbf7; }
.bg-marble-light { background: #fdfbf7; border: 1px solid #e8dcc4; }

/* CARDS THỐNG KÊ (STAT CARDS) */
.luxury-stat-card {
  border-radius: 16px; 
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.luxury-stat-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 15px 35px rgba(179, 135, 40, 0.1) !important;
}
.card-dark-gold {
  background: linear-gradient(135deg, #1a1a1a 0%, #0a0a0a 100%);
  border: 1px solid #333 !important;
}
.card-bg-icon {
  position: absolute; right: -15px; bottom: -25px;
  font-size: 6rem; color: #D4AF37; opacity: 0.1;
  transform: rotate(-15deg); pointer-events: none;
}
.card-dark-gold .card-bg-icon { opacity: 0.15; }

/* BẢNG DỮ LIỆU - DẠNG THẺ (CARD-STYLE TABLE) - Dùng lại từ AdminProducts */
.luxury-card-table { border-collapse: separate; border-spacing: 0 8px; margin-top: -8px; }
.luxury-card-table thead th { 
  font-family: 'Montserrat', sans-serif;
  font-size: 10px; color: #888; font-weight: 800; letter-spacing: 1px;
  padding: 0 15px 10px 15px; border: none; background: transparent;
}
.luxury-card-table tbody tr { background-color: #fff; transition: all 0.3s ease; border-radius: 12px; }
.product-row { box-shadow: 0 2px 5px rgba(0,0,0,0.02); border: 1px solid #f8f9fa; }
.product-row:hover { transform: scale(1.01); box-shadow: 0 8px 20px rgba(179, 135, 40, 0.08) !important; z-index: 1; position: relative; border-color: #D4AF37; }
.luxury-card-table td { padding: 15px; border-top: 1px solid transparent; border-bottom: 1px solid transparent; }
.luxury-card-table td:first-child { border-left: 2px solid transparent; border-top-left-radius: 12px; border-bottom-left-radius: 12px; }
.luxury-card-table tr:hover td:first-child { border-left-color: #D4AF37; }
.luxury-card-table td:last-child { border-right: 1px solid transparent; border-top-right-radius: 12px; border-bottom-right-radius: 12px; }

/* DANH SÁCH TOP (LIST GROUP) */
.list-item-hover { transition: all 0.3s; background: #fff; }
.list-item-hover:hover { background: #fdfbf7; transform: translateX(5px); }

/* STATUS PILLS */
.status-pill { 
  font-size: 11px; font-weight: 700; padding: 6px 12px; border-radius: 50px; 
  display: inline-flex; align-items: center; justify-content: center;
  white-space: nowrap; letter-spacing: 0.5px;
}

/* BADGES VIP & RANKS */
.badge-vip {
  background: #111; color: #D4AF37;
  font-size: 10px; font-weight: 800; text-transform: uppercase; letter-spacing: 1px;
  padding: 6px 15px; border-radius: 50px;
}

.badge-rank {
  width: 32px; height: 32px; border-radius: 50%;
  font-weight: 800; font-size: 13px; font-family: 'Montserrat', sans-serif;
  display: flex; align-items: center; justify-content: center;
}
.rank-1 { background: linear-gradient(135deg, #D4AF37, #B38728); color: #fff; border: 2px solid #fff; box-shadow: 0 4px 10px rgba(212, 175, 55, 0.4) !important;}
.rank-2 { background: linear-gradient(135deg, #e0e0e0, #999); color: #fff; border: 2px solid #fff; }
.rank-3 { background: linear-gradient(135deg, #cd7f32, #a65e2e); color: #fff; border: 2px solid #fff; }
.rank-other { background: #fdfbf7; color: #888; border: 1px solid #eaeaea; }

/* SPINNER */
.spinner-royal { width: 40px; height: 40px; border: 3px solid #eee; border-top-color: #D4AF37; border-radius: 50%; animation: spin 1s linear infinite; margin: 0 auto; }
@keyframes spin { to { transform: rotate(360deg); } }

/* Scrollbar đẹp cho danh sách Top Ranking */
.custom-scrollbar::-webkit-scrollbar { width: 4px; }
.custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: #e0e0e0; border-radius: 10px; }
.custom-scrollbar::-webkit-scrollbar-thumb:hover { background: #D4AF37; }
</style>