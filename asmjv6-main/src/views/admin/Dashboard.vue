<template>
  <div class="admin-dashboard-modern p-4 custom-scrollbar">
    
    <div class="d-flex justify-content-between align-items-center mb-5 animate__animated animate__fadeIn">
      <div class="brand-greeting">
        <h2 class="fw-bold fs-3 text-dark mb-1 font-jakarta">Hệ Thống <span class="gold-text-gradient">Điều Hành</span></h2>
        <p class="text-muted mb-0 small fw-medium">Phân tích dữ liệu kinh doanh thời gian thực hôm nay.</p>
      </div>
      <div class="d-flex align-items-center gap-3">
        <div class="status-indicator d-none d-lg-flex align-items-center bg-white px-3 py-2 rounded-pill shadow-sm border">
          <span class="dot-online me-2"></span>
          <span class="small fw-bold text-dark">Hệ thống: Sẵn sàng</span>
        </div>
        <div class="date-chip shadow-sm">
          <i class="bi bi-calendar3-event me-2"></i> {{ currentDate }}
        </div>
      </div>
    </div>

    <div v-if="isLoading" class="loader-container">
      <div class="royal-spinner"></div>
      <p class="mt-4 fw-bold gold-text-gradient animate__animated animate__pulse animate__infinite">Đang kết nối cơ sở dữ liệu...</p>
    </div>

    <div v-else class="animate__animated animate__fadeInUp">
      
      <div class="row g-4 mb-5">
        
        <div class="col-xl-4 col-md-6">
          <div class="stat-card glass-card h-100">
            <div class="card-glow bg-gold"></div>
            <div class="d-flex justify-content-between align-items-start">
              <div class="stat-info">
                <span class="label text-uppercase mb-2 d-block">Doanh Thu Toàn Viện</span>
                <h2 class="amount mb-0">{{ formatPrice(stats.totalRevenue) }}</h2>
              </div>
              <div class="stat-icon-wrapper bg-gold-subtle">
                <i class="bi bi-currency-exchange gold-text"></i>
              </div>
            </div>
            <div class="stat-footer mt-4">
              <div class="progress-mini mb-2">
                <div class="progress-bar-gold" style="width: 85%"></div>
              </div>
              <div class="d-flex justify-content-between">
                <span class="small text-success fw-bold"><i class="bi bi-graph-up-arrow"></i> +12.5%</span>
                <span class="small text-muted">So với tháng trước</span>
              </div>
            </div>
          </div>
        </div>

        <div class="col-xl-4 col-md-6">
          <div class="stat-card glass-card h-100">
            <div class="card-glow bg-warning"></div>
            <div class="d-flex justify-content-between align-items-start">
              <div class="stat-info">
                <span class="label text-uppercase mb-2 d-block">Đơn Đợi Phê Duyệt</span>
                <h2 class="amount mb-0">{{ stats.newOrdersCount }} <span class="unit">kiện</span></h2>
              </div>
              <div class="stat-icon-wrapper bg-warning-subtle">
                <i class="bi bi-box-seam-fill text-warning"></i>
              </div>
            </div>
            <div class="stat-footer mt-4">
              <router-link to="/admin/orders" class="action-btn text-warning">
                Tiến hành xử lý <i class="bi bi-chevron-right ms-1"></i>
              </router-link>
            </div>
          </div>
        </div>

        <div class="col-xl-4 col-md-12">
          <div class="stat-card glass-card h-100">
            <div class="card-glow bg-primary"></div>
            <div class="d-flex justify-content-between align-items-start">
              <div class="stat-info">
                <span class="label text-uppercase mb-2 d-block">Thành Viên VIP Mới</span>
                <h2 class="amount mb-0">{{ stats.newCustomersCount }} <span class="unit">người</span></h2>
              </div>
              <div class="stat-icon-wrapper bg-primary-subtle">
                <i class="bi bi-person-badge-fill text-primary"></i>
              </div>
            </div>
            <div class="stat-footer mt-4">
              <router-link to="/admin/users" class="action-btn text-primary">
                Xem danh sách <i class="bi bi-chevron-right ms-1"></i>
              </router-link>
            </div>
          </div>
        </div>
        
      </div>

      <div class="table-card glass-card-no-hover">
        <div class="table-header d-flex justify-content-between align-items-center p-4">
          <h5 class="fw-bold m-0 text-dark"><i class="bi bi-lightning-charge-fill gold-text me-2"></i>Giao Dịch Gần Nhất</h5>
          <router-link to="/admin/orders" class="btn btn-dark btn-sm rounded-pill px-4 fw-bold small">
            Quản lý tất cả
          </router-link>
        </div>
        
        <div class="table-responsive">
          <table class="table table-borderless align-middle mb-0">
            <thead>
              <tr>
                <th class="ps-4">ID ĐƠN</th>
                <th>KHÁCH HÀNG</th>
                <th>THỜI ĐIỂM</th>
                <th>GIÁ TRỊ</th>
                <th class="text-center pe-4">TRẠNG THÁI</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="order in stats.recentOrders" :key="order.id" class="table-row">
                <td class="ps-4"><span class="order-code">#{{ order.id }}</span></td>
                <td>
                  <div class="d-flex align-items-center">
                    <div class="avatar-circle me-3" :class="getAvatarColor(order.fullName)">
                      {{ order.fullName ? order.fullName.charAt(0).toUpperCase() : 'U' }}
                    </div>
                    <div>
                      <div class="fw-bold text-dark small">{{ order.fullName }}</div>
                      <div class="text-muted extra-small">Thành viên Empire</div>
                    </div>
                  </div>
                </td>
                <td class="text-muted extra-small">{{ formatDate(order.orderDate) }}</td>
                <td class="fw-bold text-dark">{{ formatPrice(order.totalPrice) }}</td>
                <td class="text-center pe-4">
                  <span class="status-badge" :class="getStatusClass(order.status)">
                    {{ order.status }}
                  </span>
                </td>
              </tr>
              <tr v-if="!stats.recentOrders || stats.recentOrders.length === 0">
                <td colspan="5" class="text-center py-5 text-muted fst-italic">Hệ thống chưa có dữ liệu giao dịch mới.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from 'vue';
import api from '@/api/index'; 

const isLoading = ref(true);

const stats = ref({
  totalRevenue: 0,
  newOrdersCount: 0,
  newCustomersCount: 0,
  recentOrders: [] as any[]
});

const fetchDashboardStats = async () => {
  isLoading.value = true;
  try {
    const response = await api.get('/admin/dashboard-stats');
    stats.value = response.data;
  } catch (error) {
    console.error("Lỗi khi lấy dữ liệu Dashboard:", error);
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchDashboardStats();
});

const currentDate = computed(() => {
  const options: Intl.DateTimeFormatOptions = { year: 'numeric', month: 'long', day: 'numeric' };
  return new Date().toLocaleDateString('vi-VN', options);
});

const formatPrice = (val: number | undefined | null): string => {
  if (val === undefined || val === null) return '0 ₫';
  return new Intl.NumberFormat('vi-VN').format(val) + ' ₫';
};

const formatDate = (dateString: string | null): string => {
  if (!dateString) return '';
  const date = new Date(dateString);
  const day = String(date.getDate()).padStart(2, '0');
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const year = date.getFullYear();
  const hours = String(date.getHours()).padStart(2, '0');
  const minutes = String(date.getMinutes()).padStart(2, '0');
  return `${day}/${month}/${year} ${hours}:${minutes}`;
};

const getAvatarColor = (name: string): string => {
  if (!name) return 'bg-dark';
  const charCode = name.charCodeAt(0);
  const colors = ['bg-primary', 'bg-dark', 'bg-indigo', 'bg-teal', 'bg-gold-dark'];
  return colors[charCode % colors.length];
};

const getStatusClass = (status: string): string => {
  switch (status) {
    case 'Hoàn thành': return 'status-hoanthanh';
    case 'Chờ xác nhận': return 'status-choxacnhan';
    case 'Đã hủy': return 'status-dahuy'; 
    default: return 'status-default';
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

.admin-dashboard-modern {
  background-color: #F8F9FA;
  min-height: 100vh;
  font-family: 'Plus Jakarta Sans', sans-serif;
  color: #2D3748;
}

/* HIỆU ỨNG VÀNG GOLD */
.gold-text-gradient {
  background: linear-gradient(135deg, #B38728 0%, #FBF5B7 50%, #AA771C 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  font-weight: 800;
}
.gold-text { color: #B38728 !important; }
.bg-gold-dark { background-color: #8a6312 !important; color: white; }

/* CHIPS & BUTTONS */
.date-chip {
  background: white;
  border: 1px solid #E2E8F0;
  padding: 8px 20px;
  border-radius: 50px;
  font-size: 0.85rem;
  font-weight: 600;
  color: #4A5568;
}

.dot-online {
  width: 8px; height: 8px;
  background-color: #48BB78;
  border-radius: 50%;
  display: inline-block;
  box-shadow: 0 0 10px rgba(72, 187, 120, 0.5);
  animation: pulse 2s infinite;
}

/* STAT CARDS (GLASSMORPHISM) */
.glass-card {
  background: white;
  border: 1px solid rgba(226, 232, 240, 0.8);
  border-radius: 24px;
  padding: 30px;
  position: relative;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.02);
}
.glass-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.05);
  border-color: #D4AF37;
}

.card-glow {
  position: absolute;
  top: -20px; right: -20px;
  width: 100px; height: 100px;
  filter: blur(60px);
  opacity: 0.15;
  z-index: 0;
}

.stat-icon-wrapper {
  width: 56px; height: 56px;
  display: flex; align-items: center; justify-content: center;
  border-radius: 16px;
  font-size: 1.5rem;
  z-index: 1;
}

.stat-info .label {
  font-size: 0.7rem;
  letter-spacing: 1.5px;
  font-weight: 700;
  color: #718096;
}

.stat-info .amount {
  font-size: 1.75rem;
  font-weight: 800;
  letter-spacing: -0.5px;
}

.stat-info .unit { font-size: 0.9rem; color: #A0AEC0; }

.action-btn {
  font-size: 0.85rem;
  font-weight: 700;
  text-decoration: none;
  transition: opacity 0.3s;
}
.action-btn:hover { opacity: 0.7; }

/* PROGRESS BAR */
.progress-mini { height: 6px; background: #EDF2F7; border-radius: 10px; overflow: hidden; }
.progress-bar-gold {
  height: 100%;
  background: linear-gradient(90deg, #D4AF37, #FBF5B7);
  border-radius: 10px;
}

/* TABLE STYLING */
.table-card {
  background: white;
  border-radius: 24px;
  border: 1px solid #E2E8F0;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.02);
}

.modern-table thead th {
  font-size: 0.7rem;
  font-weight: 800;
  color: #A0AEC0;
  letter-spacing: 1px;
  background: #F8FAFC;
  padding: 18px;
}

.table-row {
  transition: background 0.3s;
  border-bottom: 1px solid #F1F5F9;
}
.table-row:hover { background: #FFFDF7; }

.order-code {
  background: #EDF2F7;
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 0.8rem;
  font-weight: 700;
  color: #2D3748;
}

.avatar-circle {
  width: 40px; height: 40px;
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  color: white; font-weight: 800; font-size: 0.9rem;
}

.extra-small { font-size: 0.75rem; }

/* STATUS BADGES */
.status-badge {
  padding: 6px 16px;
  border-radius: 50px;
  font-size: 0.75rem;
  font-weight: 800;
}
.status-hoanthanh { background: #C6F6D5; color: #22543D; }
.status-choxacnhan { background: #FEFCBF; color: #744210; }
.status-dahuy { background: #FED7D7; color: #822727; }
.status-default { background: #EDF2F7; color: #4A5568; }

/* LOADING ANIMATION */
.loader-container {
  height: 400px;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
}
.royal-spinner {
  width: 50px; height: 50px;
  border: 3px solid #EDF2F7;
  border-top: 3px solid #D4AF37;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
@keyframes pulse { 0% { opacity: 0.5; } 50% { opacity: 1; } 100% { opacity: 0.5; } }

.bg-indigo { background: #667eea; }
.bg-teal { background: #38b2ac; }

/* Scrollbar đẹp */
.custom-scrollbar::-webkit-scrollbar { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track { background: #f1f1f1; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: #D4AF37; border-radius: 10px; }
</style>