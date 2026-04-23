<template>
  <div class="admin-orders-page p-4 p-md-5 custom-scrollbar animate__animated animate__fadeIn">
    
    <div class="d-flex justify-content-between align-items-center mb-5 flex-wrap gap-4 border-bottom-gold pb-4">
      <div class="d-flex align-items-center">
        <div class="royal-logo-circle me-3 shadow-sm d-flex align-items-center justify-content-center">
          <i class="bi bi-receipt gold-text fs-4"></i>
        </div>
        <div>
          <h2 class="luxury-title mb-0">QUẢN LÝ <span class="gold-text-gradient">GIAO DỊCH</span></h2>
          <p class="text-muted small mb-0 fw-bold letter-spacing-2 system-font mt-1" style="font-size: 11px;">HỆ THỐNG ĐIỀU HÀNH GOLDEN EMPIRE</p>
        </div>
      </div>
    </div>

    <div class="orders-area">
      <div class="table-responsive px-2 pb-3">
        <table class="table luxury-card-table align-middle mb-0">
          <thead>
            <tr>
              <th class="ps-4 text-uppercase letter-spacing-1">Mã Hóa Đơn</th>
              <th class="text-uppercase letter-spacing-1">Khách hàng & Liên hệ</th>
              <th class="text-uppercase letter-spacing-1">Thời gian lập</th>
              <th class="text-uppercase letter-spacing-1">Tổng cộng</th>
              <th class="text-center text-uppercase letter-spacing-1">Tình trạng</th>
              <th class="text-end pe-4 text-uppercase letter-spacing-1">Xử lý</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="order in orders" :key="order.id" 
                @dblclick="viewOrderDetails(order)" 
                class="product-row cursor-pointer animate__animated animate__fadeInUp" 
                title="Nháy đúp chuột để xem chi tiết hóa đơn">
              
              <td class="ps-4 py-3">
                <span class="id-badge shadow-sm">ID: #{{ order.id }}</span>
              </td>
              
              <td class="py-3 system-font">
                <div class="d-flex flex-column gap-1">
                  <span class="fw-bold text-dark fs-6 title-hover">{{ order.fullName }}</span>
                  <span class="text-muted small"><i class="bi bi-telephone-fill me-2 gold-text opacity-75"></i>{{ order.phoneNumber }}</span>
                  <span class="text-muted small text-wrap line-clamp-2" style="max-width: 280px;">
                    <i class="bi bi-geo-alt-fill me-2 text-danger opacity-75"></i>{{ order.address || 'Chưa cập nhật địa chỉ' }}
                  </span>
                  
                  <div class="d-flex gap-2 mt-2 align-items-center flex-wrap">
                    <span class="badge-payment">
                      <i class="bi bi-credit-card-2-front me-1"></i>{{ order.paymentMethod }}
                    </span>
                    <span v-if="order.paymentStatus === 'Đã thanh toán'" class="badge-paid">
                      <i class="bi bi-check2-circle me-1"></i> Đã thanh toán
                    </span>
                    <span v-else class="badge-unpaid">
                      <i class="bi bi-clock-history me-1"></i> Chưa thu tiền
                    </span>
                  </div>
                </div>
              </td>
              
              <td class="py-3 system-font text-muted small fw-bold letter-spacing-1">
                <i class="bi bi-calendar-event me-1"></i> {{ formatDate(order.orderDate) }}
              </td>
              
              <td class="py-3">
                <span class="fw-bold gold-text fs-5 luxury-title">{{ formatPrice(order.totalPrice) }}</span>
              </td>
              
              <td class="py-3 text-center system-font">
                <span class="status-pill" :class="getStatusClass(order.status)">
                  {{ order.status }}
                </span>
              </td>
              
              <td class="text-end pe-4 py-3" @dblclick.stop>
                <div class="d-flex justify-content-end gap-2 align-items-center action-btns">
                  
                  <button v-if="!['Chuyển khoản', 'BANK_TRANSFER', 'BANKING'].includes(order.paymentMethod) && order.paymentStatus !== 'Đã thanh toán' && order.status !== 'Đã hủy'" 
                          @click="confirmPayment(order.id)" 
                          class="btn-r btn-r-success shadow-sm" 
                          title="Xác nhận đã thu tiền mặt">
                    <i class="bi bi-cash-stack"></i>
                  </button>

                  <template v-if="order.status === 'Đang giao'">
                    <button @click="handleUpdateStatus(order.id, 'Hoàn thành', 'Khách hàng đã nhận được sản phẩm thành công?')" 
                            class="btn-r btn-r-dark shadow-sm" title="Xác nhận Hoàn thành">
                      <i class="bi bi-check2-all"></i>
                    </button>
                  </template>
                  
                  <template v-else-if="order.status === 'Hoàn thành' || order.status === 'Đã hủy'">
                    </template>
                  
                  <template v-else>
                    <button @click="handleUpdateStatus(order.id, 'Đang giao', null)" 
                            class="btn-r btn-r-gold shadow-sm" title="Tiến hành Giao hàng">
                      <i class="bi bi-truck"></i>
                    </button>
                    <button @click="handleUpdateStatus(order.id, 'Đã hủy', 'Cảnh báo: Quý khách có chắc chắn muốn HỦY giao dịch này?')" 
                            class="btn-r btn-r-delete shadow-sm" title="Hủy đơn hàng">
                      <i class="bi bi-x-lg"></i>
                    </button>
                  </template>

                  <span v-if="order.status === 'Hoàn thành'" class="text-success ms-2"><i class="bi bi-shield-check fs-4"></i></span>
                  <span v-if="order.status === 'Đã hủy'" class="text-muted opacity-50 ms-2"><i class="bi bi-slash-circle fs-4"></i></span>
                  
                </div>
              </td>
            </tr>
            
            <tr v-if="orders.length === 0">
              <td colspan="6" class="text-center py-5">
                <div class="py-5 d-flex flex-column align-items-center bg-white rounded-4 border shadow-sm">
                  <div class="spinner-royal mb-3"></div>
                  <p class="text-muted fst-italic mb-0 system-font text-uppercase letter-spacing-1 small">Hệ thống đang tải danh sách giao dịch...</p>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <div class="modal fade luxury-modal" id="orderDetailModal" tabindex="-1" aria-hidden="true" ref="orderDetailModalRef">
      <div class="modal-dialog modal-xl modal-dialog-centered">
        <div class="modal-content royal-modal-white border-0 shadow-lg">
          
          <div class="modal-header border-bottom-gold bg-fdf px-4 py-3">
            <h5 class="modal-title luxury-title fw-bold text-uppercase letter-spacing-1 text-dark">
              <i class="bi bi-receipt-cutoff gold-text me-2"></i>BIÊN LAI ĐIỆN TỬ
              <span v-if="selectedOrder" class="gold-text ms-2">#{{ selectedOrder.id }}</span>
            </h5>
            <button type="button" class="btn-close shadow-none" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          
          <div class="modal-body p-0 system-font" v-if="selectedOrder">
            <div class="row g-0">
              
              <div class="col-lg-5 p-4 p-md-5 bg-marble-light border-end">
                <h6 class="fw-bold gold-text text-uppercase small letter-spacing-1 mb-4 border-bottom border-gold-subtle pb-2">Thông tin thượng khách</h6>
                <div class="d-flex align-items-center mb-3">
                  <div class="icon-circle bg-white shadow-sm me-3"><i class="bi bi-person-fill gold-text"></i></div>
                  <strong class="text-dark fs-6">{{ selectedOrder.fullName }}</strong>
                </div>
                <div class="d-flex align-items-center mb-3">
                  <div class="icon-circle bg-white shadow-sm me-3"><i class="bi bi-telephone-fill gold-text"></i></div>
                  <span class="text-dark fw-bold">{{ selectedOrder.phoneNumber }}</span>
                </div>
                <div class="d-flex align-items-start mb-5">
                  <div class="icon-circle bg-white shadow-sm me-3"><i class="bi bi-geo-alt-fill text-danger"></i></div>
                  <span class="text-muted small lh-lg pt-1">{{ selectedOrder.address || 'Chưa có địa chỉ' }}</span>
                </div>

                <h6 class="fw-bold gold-text text-uppercase small letter-spacing-1 mb-4 border-bottom border-gold-subtle pb-2">Trạng thái Giao dịch</h6>
                <div class="bg-white p-4 rounded-3 shadow-sm border border-gold-subtle">
                  <div class="d-flex justify-content-between mb-3 border-bottom border-dashed pb-2">
                    <span class="text-muted small">Thời gian lập:</span>
                    <span class="fw-bold text-dark small">{{ formatDate(selectedOrder.orderDate) }}</span>
                  </div>
                  <div class="d-flex justify-content-between mb-3 border-bottom border-dashed pb-2 align-items-center">
                    <span class="text-muted small">Hình thức:</span>
                    <span class="badge-payment m-0">{{ selectedOrder.paymentMethod }}</span>
                  </div>
                  <div class="d-flex justify-content-between mb-3 border-bottom border-dashed pb-2 align-items-center">
                    <span class="text-muted small">Thanh toán:</span>
                    <span v-if="selectedOrder.paymentStatus === 'Đã thanh toán'" class="text-success fw-bold small"><i class="bi bi-check-circle-fill me-1"></i>Hoàn tất</span>
                    <span v-else class="text-danger fw-bold small"><i class="bi bi-clock-history me-1"></i>Chưa thu tiền</span>
                  </div>
                  <div class="d-flex justify-content-between align-items-center">
                    <span class="text-muted small">Tiến độ:</span>
                    <span class="status-pill m-0" :class="getStatusClass(selectedOrder.status)">{{ selectedOrder.status }}</span>
                  </div>
                </div>
              </div>
              
              <div class="col-lg-7 p-4 p-md-5 bg-white d-flex flex-column">
                <h6 class="fw-bold text-dark text-uppercase small letter-spacing-1 mb-4"><i class="bi bi-box-seam gold-text me-2"></i>Danh mục Tuyệt tác</h6>
                
                <div class="table-responsive flex-grow-1 border border-gold-subtle rounded-3">
                  <table class="table luxury-card-table align-middle mb-0">
                    <thead class="bg-fdf border-bottom border-gold-subtle">
                      <tr>
                        <th class="ps-4">SẢN PHẨM</th>
                        <th class="text-center">ĐƠN GIÁ</th>
                        <th class="text-center">SL</th>
                        <th class="text-end pe-4">THÀNH TIỀN</th>
                      </tr>
                    </thead>
                    <tbody>
                      <tr v-for="(item, idx) in selectedOrder.orderDetails" :key="idx" class="border-bottom border-dashed">
                        <td class="ps-4 py-3">
                          <div class="d-flex align-items-center">
                            <div class="product-frame me-3" style="width: 60px; height: 60px; padding: 5px;">
                              <img :src="getImageUrl(item.imageUrl)" class="img-fluid" @error="handleImageError">
                            </div>
                            <div class="d-flex flex-column align-items-start">
                              <span class="fw-bold text-dark small" style="max-width: 200px; line-height: 1.4;">{{ item.productName }}</span>
                              <span v-if="item.discount && item.discount > 0" class="sale-tag mt-1">
                                Khuyến mãi: -{{ item.discount }}%
                              </span>
                            </div>
                          </div>
                        </td>
                        <td class="text-center text-muted small fw-bold">{{ formatPrice(item.price) }}</td>
                        <td class="text-center fw-bold text-dark">{{ item.quantity }}</td>
                        <td class="text-end pe-4 fw-bold gold-text">{{ formatPrice(item.price * item.quantity) }}</td>
                      </tr>
                      
                      <tr v-if="!selectedOrder.orderDetails || selectedOrder.orderDetails.length === 0">
                        <td colspan="4" class="text-center py-4 text-muted fst-italic">Không tải được chi tiết tuyệt tác.</td>
                      </tr>
                    </tbody>
                  </table>
                </div>

                <div class="mt-4 p-4 bg-fdf border border-gold-subtle rounded-3 shadow-sm d-flex justify-content-between align-items-center">
                  <span class="fw-bold text-muted text-uppercase letter-spacing-1">TỔNG GIÁ TRỊ HÓA ĐƠN:</span>
                  <span class="fw-bold text-danger fs-3 luxury-title">{{ formatPrice(selectedOrder.totalPrice) }}</span>
                </div>

              </div>
            </div>
          </div>
          
          <div class="modal-footer bg-light border-top border-gold-subtle px-4 py-3">
            <button type="button" class="btn btn-outline-secondary rounded-pill px-5 py-2 fw-bold text-uppercase letter-spacing-1" data-bs-dismiss="modal">ĐÓNG HỒ SƠ</button>
          </div>
          
        </div>
      </div>
    </div>
    
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import api from '@/api/index';
// @ts-ignore
import { Modal } from 'bootstrap';

interface OrderDetail {
  productName: string;
  imageUrl: string;
  quantity: number;
  price: number;
  discount?: number; 
}

interface Order {
  id: number;
  fullName: string;
  phoneNumber: string;
  address?: string;
  paymentMethod: string;
  paymentStatus: string;
  orderDate: string;
  totalPrice: number;
  status: string;
  orderDetails?: OrderDetail[];
}

const orders = ref<Order[]>([]);

const orderDetailModalRef = ref(null);
let orderDetailModalInstance: any = null;
const selectedOrder = ref<Order | null>(null);

const fetchOrders = async () => {
  try {
    const res = await api.get<Order[]>('/admin/orders');
    orders.value = res.data;
  } catch (error) {
    console.error("Lỗi khi tải đơn hàng:", error);
  }
};

onMounted(() => {
  fetchOrders();
  if (orderDetailModalRef.value) {
    orderDetailModalInstance = new Modal(orderDetailModalRef.value);
  }
});

const viewOrderDetails = (order: Order) => {
  selectedOrder.value = order;
  if (orderDetailModalInstance) {
    orderDetailModalInstance.show();
  }
};

const getImageUrl = (img: string) => {
  if (!img) return 'https://via.placeholder.com/45';
  if (img.startsWith('http')) return img;
  return `http://localhost:8080/images/${img}`; 
};

const handleImageError = (e: any) => {
  e.target.src = 'https://via.placeholder.com/45';
};

const formatPrice = (val: number) => {
  if (!val) return '0 ₫';
  return new Intl.NumberFormat('vi-VN').format(val) + ' ₫';
};

const formatDate = (dateString: string) => {
  if (!dateString) return '';
  const date = new Date(dateString);
  const day = String(date.getDate()).padStart(2, '0');
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const year = date.getFullYear();
  const hours = String(date.getHours()).padStart(2, '0');
  const minutes = String(date.getMinutes()).padStart(2, '0');
  return `${day}/${month}/${year} ${hours}:${minutes}`;
};

const handleUpdateStatus = async (orderId: number, newStatus: string, confirmMsg: string | null) => {
  if (confirmMsg && !confirm(confirmMsg)) return;
  try {
    await api.post('/admin/orders/update-status', { orderId, status: newStatus });
    await fetchOrders(); 
  } catch (error) {
    alert("Cập nhật trạng thái thất bại!");
  }
};

const confirmPayment = async (orderId: number) => {
  if (confirm('Xác nhận ĐÃ THU TIỀN MẶT thành công từ giao dịch này?')) {
    try {
      await api.post('/admin/orders/confirm-payment', { orderId }); 
      await fetchOrders(); 
    } catch (error) {
      alert("Lỗi xác nhận thanh toán!");
    }
  }
};

// Hàm phụ trợ tạo Class CSS cho Badges Trạng thái
const getStatusClass = (status: string): string => {
  switch (status) {
    case 'Hoàn thành': return 'status-success';
    case 'Đang giao': return 'status-info';
    case 'Chờ xác nhận': return 'status-pending';
    case 'Đã hủy': return 'status-danger';
    default: return 'status-default';
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   BẠCH KIM SANG TRỌNG (WHITE MARBLE & GOLD)
========================================== */
.admin-orders-page {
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
.border-bottom-gold { border-bottom: 2px solid rgba(179, 135, 40, 0.15); }
.border-gold-subtle { border-color: rgba(179, 135, 40, 0.2) !important; }
.border-dashed { border-bottom: 1px dashed #e0e0e0 !important; }
.letter-spacing-1 { letter-spacing: 1px; }
.letter-spacing-2 { letter-spacing: 2px; }
.line-clamp-2 { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }

/* HEADER ICON */
.royal-logo-circle {
  width: 45px; height: 45px; border: 2px solid #D4AF37;
  border-radius: 50%; background: #fff;
}

/* BẢNG DỮ LIỆU - DẠNG THẺ (CARD-STYLE TABLE) */
.luxury-card-table { border-collapse: separate; border-spacing: 0 12px; margin-top: -12px; }
.luxury-card-table thead th { 
  font-family: 'Montserrat', sans-serif;
  font-size: 11px; color: #888; font-weight: 700; 
  padding: 0 15px 12px 15px; border: none; background: transparent;
}
.luxury-card-table tbody tr { background-color: #fff; transition: all 0.3s ease; border-radius: 12px; }
.product-row { box-shadow: 0 2px 8px rgba(0,0,0,0.03); }
.product-row:hover { transform: translateY(-4px); box-shadow: 0 10px 25px rgba(179, 135, 40, 0.1) !important; z-index: 1; position: relative; }
.luxury-card-table td { padding: 18px 15px; border-top: 1px solid transparent; border-bottom: 1px solid transparent; }
.luxury-card-table td:first-child { border-left: 3px solid transparent; border-top-left-radius: 12px; border-bottom-left-radius: 12px; }
.luxury-card-table tr:hover td:first-child { border-left-color: #D4AF37; }
.luxury-card-table td:last-child { border-right: 1px solid transparent; border-top-right-radius: 12px; border-bottom-right-radius: 12px; }

/* TRONG BẢNG */
.id-badge {
  background: #D4AF37; color: #fff; display: inline-block;
  font-size: 11px; padding: 4px 10px; border-radius: 6px; font-weight: 800;
}
.title-hover { transition: color 0.3s; }
.product-row:hover .title-hover { color: #B38728 !important; }

/* Các loại Badge */
.badge-payment {
  background: #f8f9fa; color: #333; border: 1px solid #ddd;
  font-size: 9px; font-weight: 800; text-transform: uppercase;
  padding: 4px 10px; border-radius: 50px; letter-spacing: 0.5px;
}
.badge-paid { background: #e6f7ed; color: #1e7e34; border: 1px solid #c3e6cb; font-size: 9px; font-weight: 800; text-transform: uppercase; padding: 4px 10px; border-radius: 50px; }
.badge-unpaid { background: #feebeb; color: #dc3545; border: 1px solid #f5c6cb; font-size: 9px; font-weight: 800; text-transform: uppercase; padding: 4px 10px; border-radius: 50px; }
.sale-tag { background: #fee2e2; color: #ef4444; font-size: 9px; font-weight: 800; padding: 3px 8px; border-radius: 4px; display: inline-block;}

/* Trạng thái đơn hàng (Pill) */
.status-pill { 
  font-size: 11px; font-weight: 800; padding: 6px 16px; border-radius: 50px; 
  display: inline-flex; align-items: center; justify-content: center;
  white-space: nowrap; letter-spacing: 0.5px; text-transform: uppercase;
}
.status-success { background: #e6f7ed; color: #1e7e34; border: 1px solid #c3e6cb; }
.status-info { background: #111; color: #D4AF37; border: 1px solid #333; }
.status-pending { background: #fff8e6; color: #d39e00; border: 1px solid #ffe8cc; }
.status-danger { background: #feebeb; color: #dc3545; border: 1px solid #f5c6cb; }
.status-default { background: #f8f9fa; color: #666; border: 1px solid #ddd; }

/* NÚT THAO TÁC (CIRCULAR) */
.btn-r {
  width: 36px; height: 36px; border-radius: 50%; border: 1px solid #eee;
  background: #fff; color: #666; transition: 0.3s; display: inline-flex; align-items: center; justify-content: center;
}
.btn-r:hover { transform: scale(1.1); color: #fff; border-color: transparent; }
.btn-r-success:hover { background: #1e7e34; }
.btn-r-dark:hover { background: #111; }
.btn-r-gold:hover { background: #D4AF37; }
.btn-r-delete:hover { background: #dc3545; }

/* MODAL TRẮNG SANG TRỌNG */
.royal-modal-white { border-radius: 16px; overflow: hidden; border: none; }
.bg-fdf { background: #fdfbf7; }
.bg-marble-light { background: #fcfcfc url('https://www.transparenttextures.com/patterns/white-marble.png'); }
.icon-circle { width: 35px; height: 35px; border-radius: 50%; display: flex; justify-content: center; align-items: center; border: 1px solid #eee;}

.product-frame {
  background: #fdfdfd; border: 1px solid #eee; border-radius: 8px; 
  display: flex; align-items: center; justify-content: center;
}
.product-frame img { max-height: 100%; object-fit: contain; mix-blend-mode: multiply; }

/* SPINNER */
.spinner-royal { width: 40px; height: 40px; border: 3px solid #eee; border-top-color: #D4AF37; border-radius: 50%; animation: spin 1s linear infinite; margin: 0 auto; }
@keyframes spin { to { transform: rotate(360deg); } }

/* Scrollbar đẹp */
.custom-scrollbar::-webkit-scrollbar { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track { background: #f1f1f1; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: #D4AF37; border-radius: 10px; }
</style>