<template>
  <div class="order-detail-page min-vh-100 pb-5 animate__animated animate__fadeIn">
    
    <div v-if="isLoading" class="text-center py-5 mt-5 d-flex flex-column align-items-center">
      <div class="spinner-royal mb-3"></div>
      <p class="text-muted fw-bold text-uppercase small letter-spacing-1 system-font">Đang tải hồ sơ giao dịch...</p>
    </div>

    <div v-else-if="!order" class="container py-5 text-center mt-5 empty-state bg-white shadow-sm rounded-4 border border-gold-subtle p-5" style="max-width: 600px;">
      <i class="bi bi-exclamation-triangle display-1 gold-text opacity-50 mb-4 d-block"></i>
      <h3 class="luxury-title text-dark fw-bold text-uppercase letter-spacing-1 mb-3">Không tìm thấy giao dịch</h3>
      <p class="text-muted mb-4 system-font">Mã giao dịch này không tồn tại hoặc quý khách không có quyền truy cập.</p>
      <router-link to="/orders" class="btn btn-outline-gold rounded-pill px-5 py-3 fw-bold text-uppercase letter-spacing-1 system-font">Trở lại Lịch sử</router-link>
    </div>

    <div class="container py-5 system-font" v-else>
      <div class="row justify-content-center">
        <div class="col-lg-9">
          
          <div class="d-flex justify-content-between align-items-center mb-4 border-bottom border-gold-subtle pb-3">
            <div class="d-flex align-items-center">
              <div class="royal-logo-circle me-3 shadow-sm d-flex align-items-center justify-content-center" style="width: 45px; height: 45px;">
                <i class="bi bi-file-earmark-text-fill gold-text fs-5"></i>
              </div>
              <h3 class="luxury-title fw-bold mb-0 text-uppercase letter-spacing-1 text-dark">Hồ sơ Giao dịch</h3>
            </div>
            <router-link to="/orders" class="btn btn-light rounded-pill btn-sm text-uppercase fw-bold letter-spacing-1 border shadow-sm px-3 py-2 text-muted btn-hover-gold">
              <i class="bi bi-arrow-left me-2"></i>Trở về
            </router-link>
          </div>

          <div v-if="alert.success" class="alert custom-alert-success alert-dismissible fade show rounded-3 mb-4 shadow-sm" role="alert">
            <i class="bi bi-check-circle-fill me-2 fs-5"></i>{{ alert.success }}
            <button type="button" class="btn-close shadow-none" @click="alert.success = ''"></button>
          </div>
          <div v-if="alert.error" class="alert custom-alert-danger alert-dismissible fade show rounded-3 mb-4 shadow-sm" role="alert">
            <i class="bi bi-exclamation-triangle-fill me-2 fs-5"></i>{{ alert.error }}
            <button type="button" class="btn-close shadow-none" @click="alert.error = ''"></button>
          </div>

          <div class="card border-0 shadow-sm rounded-4 mb-4 bg-white border border-gold-subtle animate__animated animate__fadeInUp">
            <div class="card-body p-4 p-md-5 text-center bg-marble-light rounded-4">
              <h4 class="luxury-title fw-bold mb-3 text-uppercase letter-spacing-1"
                  :class="order.status === 'Chờ xác nhận' ? 'text-warning' : (order.status === 'Đã hủy' ? 'text-danger' : 'text-success')">
                <i v-if="order.status === 'Hoàn thành'" class="bi bi-check2-circle me-2"></i>
                <i v-if="order.status === 'Đã hủy'" class="bi bi-x-circle me-2"></i>
                {{ order.status }}
              </h4>
              <div class="text-muted small letter-spacing-1 d-flex flex-wrap justify-content-center gap-3">
                <span class="bg-white px-3 py-1 rounded-pill border">Mã giao dịch: <strong class="text-dark">#{{ order.code || order.id }}</strong></span>
                <span class="bg-white px-3 py-1 rounded-pill border">Ngày lập: <strong class="text-dark">{{ formatDate(order.orderDate) }}</strong></span>
              </div>
            </div>
          </div>

          <div class="row g-4 mb-4 animate__animated animate__fadeInUp" style="animation-delay: 0.1s;">
            
            <div class="col-md-6">
              <div class="card border-gold-subtle shadow-sm rounded-4 h-100 bg-white">
                <div class="card-header bg-fdf py-3 fw-bold border-bottom border-gold-subtle d-flex align-items-center rounded-top-4">
                  <i class="bi bi-geo-alt-fill gold-text me-2 fs-5"></i>
                  <span class="text-uppercase letter-spacing-1 small text-dark">Địa chỉ nhận hàng</span>
                </div>
                <div class="card-body p-4">
                  <div class="d-flex mb-2 align-items-center">
                    <span class="text-uppercase letter-spacing-1 text-muted me-2" style="font-size: 10px; width: 85px;">Người nhận:</span> 
                    <strong class="text-dark fs-6">{{ order.fullName }}</strong>
                  </div>
                  <div class="d-flex mb-2 align-items-center">
                    <span class="text-uppercase letter-spacing-1 text-muted me-2" style="font-size: 10px; width: 85px;">Điện thoại:</span> 
                    <strong class="text-dark">{{ order.phoneNumber }}</strong>
                  </div>
                  <div class="d-flex">
                    <span class="text-uppercase letter-spacing-1 text-muted me-2 pt-1" style="font-size: 10px; width: 85px;">Địa chỉ:</span> 
                    <span class="text-dark fw-medium lh-lg small">{{ order.address }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="col-md-6">
              <div class="card border-gold-subtle shadow-sm rounded-4 h-100 bg-white">
                <div class="card-header bg-fdf py-3 fw-bold border-bottom border-gold-subtle d-flex align-items-center rounded-top-4">
                  <i class="bi bi-credit-card-2-front gold-text me-2 fs-5"></i>
                  <span class="text-uppercase letter-spacing-1 small text-dark">Thanh toán</span>
                </div>
                <div class="card-body p-4">
                  <div class="mb-3">
                    <span class="text-uppercase letter-spacing-1 text-muted d-block mb-1" style="font-size: 10px;">Phương thức:</span> 
                    <strong class="text-dark border px-2 py-1 rounded-2 bg-light small"><i class="bi bi-wallet2 me-2"></i>{{ order.paymentMethod === 'BANKING' ? 'Chuyển khoản (PayOS)' : 'Thanh toán tiền mặt (COD)' }}</strong>
                  </div>
                  
                  <div v-if="order.paymentMethod === 'BANKING'" class="mt-3 border-top border-dashed pt-3">
                    <span class="text-uppercase letter-spacing-1 text-muted d-block mb-1" style="font-size: 10px;">Tình trạng:</span>
                    <span v-if="order.paymentStatus === 'Đã thanh toán'" class="text-success fw-bold bg-success-light px-3 py-1 rounded-pill small border">
                      <i class="bi bi-shield-check me-1"></i>Đã thanh toán
                    </span>
                    <span v-else class="text-danger fw-bold bg-danger-light px-3 py-1 rounded-pill small border">
                      <i class="bi bi-clock-history me-1"></i>Chưa thanh toán
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div v-if="order.paymentMethod === 'BANKING' && order.paymentStatus !== 'Đã thanh toán'" class="text-center mb-5 animate__animated animate__pulse">
            <button @click="handlePayment(order.id)" class="btn btn-royal-gold rounded-pill text-uppercase fw-bold letter-spacing-1 px-5 py-3 shadow-lg" :disabled="isPaying">
              <span v-if="isPaying" class="spinner-border spinner-border-sm me-2"></span>
              <span v-else><i class="bi bi-qr-code-scan me-2"></i>THANH TOÁN NGAY QUA PAYOS</span>
            </button>
            <p class="text-muted small mt-3 letter-spacing-1 fw-bold"><i class="bi bi-shield-lock-fill me-1 gold-text"></i>Giao dịch mã hóa an toàn 2048-bit</p>
          </div>

          <div class="card border-gold-subtle shadow-sm rounded-4 mb-5 bg-white overflow-hidden animate__animated animate__fadeInUp" style="animation-delay: 0.2s;">
            <div class="card-header bg-fdf py-3 fw-bold border-bottom border-gold-subtle d-flex align-items-center">
              <i class="bi bi-box-seam gold-text me-2 fs-5"></i>
              <span class="text-uppercase letter-spacing-1 small text-dark">Tuyệt tác đã chọn</span>
            </div>
            
            <div class="card-body p-0">
              <div v-for="detail in order.orderDetails" :key="detail.productId" class="d-flex align-items-center p-4 border-bottom border-dashed bg-white item-hover">
                <div class="img-wrap border border-gold-subtle p-1 me-4 bg-fdf rounded-3 shadow-sm">
                  <img :src="getImageUrl(detail.imageUrl)" class="img-fluid" @error="handleImageError">
                </div>
                
                <div class="flex-grow-1">
                  <h6 class="fw-bold mb-1 luxury-font fs-5">
                    <router-link :to="`/product/${detail.productId}`" class="text-dark text-decoration-none title-hover">{{ detail.name || detail.productName }}</router-link>
                  </h6>
                  <small class="text-muted letter-spacing-1 d-block mb-2 fw-bold">{{ formatPrice(detail.price) }}</small>
                  
                  <div class="d-flex justify-content-between align-items-end mt-3">
                    <span class="fw-bold small text-muted text-uppercase letter-spacing-1 bg-light border px-2 py-1 rounded-2" style="font-size: 11px;">Số lượng: <strong class="text-dark ms-1">{{ detail.quantity }}</strong></span>
                    
                    <button v-if="order.status === 'Hoàn thành'"
                            class="btn btn-outline-gold btn-sm text-uppercase fw-bold px-3 py-1 letter-spacing-1 rounded-pill"
                            style="font-size: 10px;"
                            data-bs-toggle="modal" 
                            data-bs-target="#reviewModal"
                            @click="prepareReview(detail)">
                      <i class="bi bi-star-fill me-1"></i>Đánh giá
                    </button>
                  </div>
                </div>
              </div>

              <div class="p-4 p-md-5 bg-marble-light border-top border-gold-subtle">
                <div class="d-flex justify-content-between mb-3 text-muted small text-uppercase letter-spacing-1 fw-bold">
                  <span>Giá trị tuyệt tác</span>
                  <span class="text-dark">{{ formatPrice(order.totalPrice) }}</span>
                </div>
                <div class="d-flex justify-content-between mb-4 text-muted small text-uppercase letter-spacing-1 fw-bold border-bottom border-dashed pb-3">
                  <span>Dịch vụ vận chuyển VIP</span>
                  <span class="gold-text">Đặc quyền Miễn phí</span>
                </div>
                
                <div class="d-flex justify-content-between align-items-center pt-2">
                  <span class="fw-bold fs-6 text-uppercase letter-spacing-1 text-dark">Tổng thanh toán</span>
                  <span class="fw-bold display-6 text-danger luxury-title">{{ formatPrice(order.totalPrice) }}</span>
                </div>
              </div>
            </div>
          </div>
          
        </div>
      </div>
    </div>

    <div class="modal fade luxury-modal" id="reviewModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content rounded-4 border-0 shadow-lg overflow-hidden royal-modal-white system-font">
          
          <div class="modal-header border-bottom-gold bg-fdf px-4 py-3">
            <h5 class="modal-title luxury-title fw-bold text-uppercase letter-spacing-1 text-dark">
              <i class="bi bi-stars gold-text me-2"></i>Chia sẻ trải nghiệm
            </h5>
            <button type="button" class="btn-close shadow-none" data-bs-dismiss="modal"></button>
          </div>
          
          <form @submit.prevent="submitReview">
            <div class="modal-body p-4 p-md-5 bg-white">
              <p class="text-center small text-uppercase letter-spacing-1 text-muted mb-2 fw-bold">Tuyệt tác</p>
              <p class="text-center fw-bold luxury-title fs-5 text-dark mb-4 pb-3 border-bottom border-dashed">{{ reviewForm.productName }}</p>

              <div class="mb-4 text-center">
                <label class="form-label d-block fw-bold text-uppercase letter-spacing-1 small text-dark mb-3">Mức độ hài lòng</label>
                <div class="rate mx-auto bg-light border rounded-pill d-inline-flex px-3 py-1">
                  <input type="radio" id="star5" value="5" v-model="reviewForm.rating" />
                  <label for="star5" title="5 sao">5 stars</label>
                  <input type="radio" id="star4" value="4" v-model="reviewForm.rating" />
                  <label for="star4" title="4 sao">4 stars</label>
                  <input type="radio" id="star3" value="3" v-model="reviewForm.rating" />
                  <label for="star3" title="3 sao">3 stars</label>
                  <input type="radio" id="star2" value="2" v-model="reviewForm.rating" />
                  <label for="star2" title="2 sao">2 stars</label>
                  <input type="radio" id="star1" value="1" v-model="reviewForm.rating" />
                  <label for="star1" title="1 sao">1 star</label>
                </div>
              </div>

              <div class="mb-3">
                <label class="form-label fw-bold text-uppercase letter-spacing-1 small text-dark mb-2">Cảm nhận của quý khách</label>
                <textarea v-model="reviewForm.comment" class="form-control custom-textarea p-3" rows="4" placeholder="Thiết kế, chất liệu, trải nghiệm dịch vụ..." required></textarea>
              </div>
            </div>
            
            <div class="modal-footer border-top-gold bg-fdf px-4 py-3">
              <button type="button" class="btn text-muted text-uppercase fw-bold letter-spacing-1 small border rounded-pill bg-white shadow-sm px-4" data-bs-dismiss="modal" ref="closeModalBtn">Hủy bỏ</button>
              <button type="submit" class="btn btn-royal-gold text-uppercase fw-bold letter-spacing-1 px-4 py-2 rounded-pill shadow-sm" :disabled="isSubmittingReview">
                <span v-if="isSubmittingReview" class="spinner-border spinner-border-sm me-2"></span><i v-else class="bi bi-send-fill me-2"></i>Gửi đánh giá
              </button>
            </div>
          </form>
          
        </div>
      </div>
    </div>
    
  </div>
</template>

<script setup lang="ts">
// GIỮ NGUYÊN HOÀN TOÀN LOGIC CỦA BẠN
import { ref, reactive, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import api from '@/api/index';

const route = useRoute();
const isLoading = ref(true);
const isPaying = ref(false);
const order = ref<any>(null);

const alert = reactive({ success: '', error: '' });
const closeModalBtn = ref<HTMLElement | null>(null);
const isSubmittingReview = ref(false);

const reviewForm = reactive({
  productId: null as number | null,
  productName: '',
  rating: 5,
  comment: ''
});

const getUserEmail = () => {
  try {
    let email = localStorage.getItem('user') || localStorage.getItem('email');
    if (email) return email.replace(/"/g, ''); 
  } catch (e) { return ''; }
  return '';
};

const fetchOrderDetail = async () => {
  isLoading.value = true;
  const emailParam = getUserEmail();
  try {
    const res = await api.get(`/orders/detail/${route.params.id}?email=${encodeURIComponent(emailParam)}`);
    order.value = res.data;
  } catch (error) {
    console.error("Lỗi lấy chi tiết đơn hàng:", error);
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchOrderDetail();
});

// HÀM THANH TOÁN ĐÃ ĐƯỢC CHỈNH ĐỂ ĐỌC ĐÚNG JSON TỪ SPRING BOOT
const handlePayment = async (orderId: number) => {
  isPaying.value = true;
  try {
    const res = await api.post(`/orders/${orderId}/pay`);
    
    if (res.data && res.data.url) {
      window.location.href = res.data.url; 
    } 
    else if (res.data && res.data.checkoutUrl) {
      window.location.href = res.data.checkoutUrl; 
    } 
    else if (res.data && res.data.data && res.data.data.checkoutUrl) {
      window.location.href = res.data.data.checkoutUrl;
    } 
    else {
      // Sửa alert thành window.alert
      window.alert("Hệ thống ngân hàng đang bận, không nhận được link thanh toán!");
    }

  } catch (error: any) {
    console.error("Lỗi khi chuyển hướng PayOS:", error);
    const msg = error.response?.data?.error || "Có lỗi kết nối đến cổng thanh toán bảo mật! Vui lòng thử lại.";
    // Sửa alert thành window.alert
    window.alert(msg);
  } finally {
    isPaying.value = false;
  }
};

const prepareReview = (detail: any) => {
  const pId = detail.productId || detail.id; 
  if (!pId) {
    console.error("Lỗi: Không tìm thấy ID sản phẩm trong dữ liệu!", detail);
    return;
  }
  reviewForm.productId = pId;
  reviewForm.productName = detail.name || detail.productName;
  reviewForm.rating = 5;
  reviewForm.comment = '';
  
  alert.success = ''; 
  alert.error = '';
};

const submitReview = async () => {
  isSubmittingReview.value = true;
  const emailParam = getUserEmail();
  try {
    await api.post(`/reviews/add?email=${encodeURIComponent(emailParam)}`, {
      orderId: order.value.id,
      productId: reviewForm.productId,
      rating: reviewForm.rating,
      comment: reviewForm.comment
    });
    
    alert.success = "Chân thành cảm ơn những đánh giá quý báu của quý khách!";
    if (closeModalBtn.value) closeModalBtn.value.click(); 
    
  } catch (error) {
    alert.error = "Quý khách đã đánh giá tuyệt tác này hoặc có lỗi xảy ra.";
    if (closeModalBtn.value) closeModalBtn.value.click();
  } finally {
    isSubmittingReview.value = false;
  }
};

const formatPrice = (val: number) => {
  if (!val) return '0 ₫';
  return new Intl.NumberFormat('vi-VN').format(val) + ' ₫';
};

const formatDate = (dateString: string) => {
  if (!dateString) return '';
  const d = new Date(dateString);
  const day = String(d.getDate()).padStart(2, '0');
  const month = String(d.getMonth() + 1).padStart(2, '0');
  const year = d.getFullYear();
  const hours = String(d.getHours()).padStart(2, '0');
  const minutes = String(d.getMinutes()).padStart(2, '0');
  return `${day}/${month}/${year} ${hours}:${minutes}`;
};

const getImageUrl = (img: string) => {
  if (!img) return 'https://via.placeholder.com/80';
  if (img.startsWith('http')) return img;
  return `http://localhost:8080/images/${img}`; 
};

const handleImageError = (e: any) => {
  e.target.src = 'https://via.placeholder.com/80';
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   BẠCH KIM SANG TRỌNG (WHITE MARBLE & GOLD)
========================================== */
.order-detail-page {
  background-color: #fdfaf5; /* Nền kem sáng hoàng gia */
  background-image: url('https://www.transparenttextures.com/patterns/white-marble.png');
}

/* ĐỒNG BỘ FONT CHỮ */
.luxury-title { font-family: 'Cinzel', serif; }
.system-font { font-family: 'Montserrat', sans-serif; }

.gold-text { color: #B38728 !important; }
.text-danger { color: #dc3545 !important; }
.border-gold-subtle { border-color: rgba(179, 135, 40, 0.2) !important; }
.border-bottom-gold { border-bottom: 2px solid rgba(179, 135, 40, 0.15); }
.border-top-gold { border-top: 1px solid rgba(179, 135, 40, 0.15); }
.border-dashed { border-bottom: 1px dashed #e0e0e0 !important; }
.letter-spacing-1 { letter-spacing: 1px; }

/* Các Nền */
.bg-fdf { background: #fdfbf7; }
.bg-marble-light { background: #fcfcfc url('https://www.transparenttextures.com/patterns/white-marble.png'); }
.bg-success-light { background: #e6f7ed; border-color: #c3e6cb;}
.bg-danger-light { background: #feebeb; border-color: #f5c6cb;}

/* HEADER ICON */
.royal-logo-circle {
  border: 2px solid #D4AF37; border-radius: 50%; background: #fff;
}

/* Alerts */
.custom-alert-success { background: #fdfbf7; border: 1px solid #D4AF37; border-left: 4px solid #D4AF37; color: #B38728; }
.custom-alert-danger { background: #fff5f5; border: 1px solid #dc3545; border-left: 4px solid #8b0000; color: #8b0000; }

/* Hình ảnh Sản phẩm */
.img-wrap { width: 90px; height: 90px; display: flex; align-items: center; justify-content: center; }
.img-wrap img { max-width: 100%; max-height: 100%; object-fit: contain; mix-blend-mode: multiply; }
.item-hover { transition: 0.3s; }
.item-hover:hover { background-color: #fdfbf7 !important; }

/* Nút Trở về */
.btn-hover-gold:hover { background: #fff; border-color: #D4AF37 !important; color: #B38728 !important; }
.title-hover { transition: color 0.3s; }
.title-hover:hover { color: #B38728 !important; }

/* NÚT GOLD CHÍNH */
.btn-royal-gold {
  background: linear-gradient(135deg, #D4AF37 0%, #AA771C 100%);
  color: #fff !important; border: none; transition: all 0.4s;
}
.btn-royal-gold:hover:not(:disabled) {
  transform: translateY(-2px); box-shadow: 0 8px 20px rgba(179, 135, 40, 0.4) !important;
}
.btn-outline-gold {
  background: #fff; border: 2px solid #D4AF37; color: #B38728;
  transition: all 0.3s ease;
}
.btn-outline-gold:hover { background: #D4AF37; color: #fff; box-shadow: 0 4px 10px rgba(212, 175, 55, 0.3); }

/* Modal & Form Đánh giá */
.royal-modal-white { background: #fff; }
.custom-textarea { 
  border: 1px solid #e0e0e0; background: #fcfcfc; transition: all 0.3s; font-size: 14px; border-radius: 12px; font-weight: 500;
}
.custom-textarea:focus { border-color: #D4AF37; background: #fff; outline: none; box-shadow: 0 0 0 0.25rem rgba(212, 175, 55, 0.15); }

/* Rating Stars */
.rate { display: inline-flex; flex-direction: row-reverse; align-items: center;}
.rate input { display: none; }
.rate label {
  float: right; width: 1.2em; overflow: hidden; white-space: nowrap;
  cursor: pointer; font-size: 30px; color: #e0e0e0; transition: 0.2s; text-align: center;
}
.rate label:before { content: '★'; }
.rate input:checked ~ label { color: #D4AF37; }
.rate label:hover, .rate label:hover ~ label { color: #B38728; }
.rate input:checked + label:hover,
.rate input:checked + label:hover ~ label,
.rate input:checked ~ label:hover,
.rate input:checked ~ label:hover ~ label,
.rate label:hover ~ input:checked ~ label { color: #8a6312; text-shadow: 0 0 5px rgba(212, 175, 55, 0.5);}

/* SPINNER */
.spinner-royal { width: 40px; height: 40px; border: 3px solid #eee; border-top-color: #D4AF37; border-radius: 50%; animation: spin 1s linear infinite; margin: 0 auto; }
@keyframes spin { to { transform: rotate(360deg); } }
</style>