<template>
  <div class="luxury-cart-page light-royal-theme custom-scrollbar-container">
    <div class="container py-5 mt-4">
      
      <div class="d-flex align-items-end mb-5 border-bottom pb-4 border-gold-subtle" data-aos="fade-down">
        <div class="d-flex align-items-center">
          <i class="bi bi-crown-fill fs-2 gold-text me-3 animate-float-subtle"></i>
          <h2 class="royal-font fw-bold mb-0 text-uppercase letter-spacing-2 gold-text-gradient text-glow">Tuyệt Tác Trong Giỏ</h2>
        </div>
        <span class="text-gold-dark ms-4 pb-1 fw-bold letter-spacing-1 montserrat-font fs-6">({{ cartStore.items.length }} vật phẩm)</span>
      </div>

      <div v-if="cartStore.items.length === 0" class="text-center py-5 my-5 empty-cart-box" data-aos="zoom-in">
        <i class="bi bi-bag-x display-1 gold-text opacity-50 mb-4 d-block"></i>
        <h3 class="royal-font fw-bold text-uppercase text-dark-wood">Khay lưu trữ đang trống</h3>
        <p class="text-muted-dark mb-4 letter-spacing-1 montserrat-font mt-3">Quý khách chưa chọn được báu vật thời gian nào cho bộ sưu tập.</p>
        <router-link to="/products" class="btn-royal-gold px-5 py-3 mt-4 fw-bold text-uppercase letter-spacing-2 d-inline-block text-decoration-none">
          Chiêm ngưỡng ngay
        </router-link>
      </div>

      <div v-else class="row g-5 mt-2" data-aos="fade-up">
        
        <div class="col-lg-8">
          <div class="d-none d-md-flex row text-gold-dark small fw-bold text-uppercase mb-3 px-3 letter-spacing-2">
            <div class="col-6">Báu vật</div>
            <div class="col-3 text-center">Số lượng</div>
            <div class="col-3 text-end">Giá trị</div>
          </div>

          <div v-for="item in cartStore.items" :key="item.productId" class="cart-item-light py-4 mb-3 border-bottom border-gold-subtle">
            <div class="row align-items-center px-3">
              
              <div class="col-12 col-md-6 d-flex align-items-center">
                <div class="img-container-light p-2 bg-white luxury-shadow-sm">
                  <img :src="getImageUrl(item.imageUrl)" class="img-fluid product-img" :alt="item.name" @error="handleImageError">
                </div>
                <div class="ms-4">
                  <h6 class="fw-bold mb-2">
                    <router-link :to="`/product/${item.productId}`" class="text-dark-wood text-decoration-none product-title-light royal-font fs-5">
                      {{ item.name }}
                    </router-link>
                  </h6>
                  <p class="text-muted-dark small mb-0 letter-spacing-1 text-uppercase montserrat-font fw-medium">Serial: #{{ item.productId }}</p>
                  <h6 class="fw-bold gold-text mt-2 d-md-none font-heading fs-5">{{ formatPrice(item.price) }}</h6>
                </div>
              </div>

              <div class="col-6 col-md-3 mt-4 mt-md-0 d-flex justify-content-center">
                <div class="quantity-control-light">
                  <button @click="cartStore.updateQuantity(item.productId, -1)" class="q-btn-light"><i class="bi bi-dash"></i></button>
                  <input type="number" :value="item.quantity" class="q-input-light montserrat-font" readonly>
                  <button @click="cartStore.updateQuantity(item.productId, 1)" class="q-btn-light"><i class="bi bi-plus"></i></button>
                </div>
              </div>

              <div class="col-6 col-md-3 mt-4 mt-md-0 text-end">
                <h6 class="fw-bold text-dark-wood mb-2 d-none d-md-block font-heading fs-5">{{ formatPrice(item.price * item.quantity) }}</h6>
                <button @click="cartStore.removeItem(item.productId)" class="btn-remove-light small text-uppercase montserrat-font">
                  <i class="bi bi-x-lg me-1"></i> Loại bỏ
                </button>
              </div>

            </div>
          </div>

          <div class="mt-5">
            <router-link to="/products" class="back-link-light text-decoration-none fw-bold text-gold-dark text-uppercase letter-spacing-1 montserrat-font">
              <i class="bi bi-arrow-left me-2"></i> Tiếp tục hành trình mua sắm
            </router-link>
          </div>
        </div>

        <div class="col-lg-4">
          <div class="summary-card-light sticky-top">
            <div class="card-inner-light p-4 p-lg-5">
              <h5 class="royal-font fw-bold mb-4 text-uppercase border-bottom pb-3 border-gold-subtle text-center gold-text">Thanh toán đơn hàng</h5>
              
              <div class="d-flex justify-content-between mb-3 text-muted-dark montserrat-font">
                <span class="letter-spacing-1 fw-medium">Giá trị vật phẩm</span>
                <span class="fw-bold text-dark-wood">{{ formatPrice(cartStore.totalPrice) }}</span>
              </div>
             
              <div class="d-flex justify-content-between mb-4 text-muted-dark montserrat-font">
                <span class="letter-spacing-1 fw-medium">Đặc quyền vận chuyển</span>
                <span class="fw-bold text-uppercase small premium-free-text">Premium Free</span>
              </div>
              
              <div class="light-divider my-4"></div>
              
              <div class="d-flex justify-content-between align-items-center mb-5">
                <span class="text-uppercase fw-bold letter-spacing-1 text-dark-wood montserrat-font">Tổng giá trị</span>
                <span class="h3 royal-font fw-bold gold-text mb-0">{{ formatPrice(cartStore.totalPrice) }}</span>
              </div>
              
              <router-link to="/checkout" class="btn-royal-gold w-100 py-3 text-center d-block text-decoration-none montserrat-font text-uppercase letter-spacing-1">
                Tiến Hành Thanh Toán
              </router-link>
              
              <div class="text-center mt-5 pb-2 border-top border-gold-subtle pt-4 position-relative">
                <div class="royal-ornament gold-text-gradient mb-2">⚜</div>
                <p class="security-text-royal text-gold-dark mb-0 text-uppercase letter-spacing-2 montserrat-font fw-bold">
                    Bảo mật bởi Golden Empire
                </p>
              </div>
            </div>
          </div>
        </div>
        
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useCartStore } from '@/stores/cartStore';

const cartStore = useCartStore();

const formatPrice = (val: number) => new Intl.NumberFormat('vi-VN').format(val) + ' ₫';

const getImageUrl = (img: string) => {
  if (!img) return 'https://via.placeholder.com/150?text=GOLDEN+EMPIRE';
  if (img.startsWith('http')) return img;
  return `http://localhost:8080/images/${img}`; 
};

const handleImageError = (e: any) => {
  e.target.src = 'https://via.placeholder.com/150?text=GOLDEN+EMPIRE';
};
</script>

<style scoped>
/* CHỈ DÙNG FONT HỖ TRỢ TIẾNG VIỆT HOÀN TOÀN: Playfair Display và Montserrat */
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&family=Playfair+Display:ital,wght@0,600;0,700;0,900;1,600&display=swap');

/* ==========================================
   THEME: BẠCH KIM HOÀNG GIA - VIP LUXURY
========================================== */
.luxury-cart-page.light-royal-theme { 
  background-color: #FAF9F5; /* Nền kem cực kỳ nhạt, ấm áp */
  color: #2C2519; 
  min-height: 100vh;
  padding-top: 60px;
  
  /* XỬ LÝ RĂNG CƯA & LÀM MƯỢT FONT CHỮ */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
}

.royal-font { font-family: 'Playfair Display', serif; }
.montserrat-font { font-family: 'Montserrat', sans-serif; }

/* Colors & Gradients - Vàng đồng chuẩn quý tộc */
.gold-text-gradient {
    background: linear-gradient(to right, #9C7C38, #D4AF37, #9C7C38);
    -webkit-background-clip: text; 
    -webkit-text-fill-color: transparent;
}
.text-glow {
    filter: drop-shadow(0 2px 4px rgba(212, 175, 55, 0.3));
}
.gold-text { color: #B59443 !important; }
.text-gold-dark { color: #8A6A24 !important; }
.text-dark-wood { color: #1a1510 !important; }
.text-muted-dark { color: #6A6051 !important; }

.premium-free-text { color: #8B0000; font-weight: 800; letter-spacing: 1px; }

.letter-spacing-1 { letter-spacing: 1.5px; }
.letter-spacing-2 { letter-spacing: 2.5px; }

/* Borders */
.border-gold-subtle { border-color: rgba(181, 148, 67, 0.2) !important; }
.luxury-shadow-sm { box-shadow: 0 4px 20px rgba(0,0,0,0.06); }

/* ---------------------------------
   GIỎ HÀNG TRỐNG
--------------------------------- */
.empty-cart-box {
  background: #ffffff;
  background-image: 
    linear-gradient(rgba(255,255,255,0.92), rgba(255,255,255,0.92)),
    url('https://www.transparenttextures.com/patterns/white-marble.png');
  border: 2px double rgba(181, 148, 67, 0.5); /* Viền kép hoàng gia */
  padding: 80px 40px;
  box-shadow: 0 20px 50px rgba(138, 106, 36, 0.08);
  border-radius: 4px;
}

/* ---------------------------------
   DANH SÁCH VẬT PHẨM
--------------------------------- */
.cart-item-light {
  transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
  border-radius: 4px;
}
.cart-item-light:hover {
  background: #ffffff;
  box-shadow: 0 15px 35px rgba(138, 106, 36, 0.1);
  transform: translateY(-3px);
  border-color: transparent !important;
}

/* Ảnh sản phẩm */
.img-container-light {
  width: 120px; height: 120px;
  border: 1px solid rgba(181, 148, 67, 0.2);
  display: flex; align-items: center; justify-content: center;
  border-radius: 2px;
  background-color: #fff;
}
.product-img { max-height: 100%; object-fit: contain; mix-blend-mode: multiply; transition: transform 0.6s ease; }
.cart-item-light:hover .product-img { transform: scale(1.1); }

.product-title-light { transition: 0.3s; font-style: italic; }
.product-title-light:hover { color: #B59443 !important; }

/* Quantity Selector Light */
.quantity-control-light {
  display: flex; align-items: center;
  border: 1px solid rgba(181, 148, 67, 0.5);
  background: #fff;
  border-radius: 2px;
}
.q-btn-light {
  width: 35px; height: 35px; border: none; background: transparent;
  color: #1a1510; transition: 0.3s;
}
.q-btn-light:hover { background: #FAF9F5; color: #B59443; }
.q-input-light {
  width: 45px; border: none; border-left: 1px solid rgba(181, 148, 67, 0.2); border-right: 1px solid rgba(181, 148, 67, 0.2);
  background: transparent; color: #1a1510;
  text-align: center; font-weight: bold; height: 35px;
}
.q-input-light::-webkit-inner-spin-button { -webkit-appearance: none; }

.btn-remove-light {
  background: transparent; border: none; color: #888; transition: 0.3s; font-weight: 600;
}
.btn-remove-light:hover { color: #8b0000; }

.back-link-light { transition: 0.3s; }
.back-link-light:hover { color: #B59443 !important; }

/* ---------------------------------
   TÓM TẮT ĐƠN HÀNG (VIP ROYAL CERTIFICATE CARD)
--------------------------------- */
.summary-card-light {
  background: #ffffff;
  background-image: 
    linear-gradient(rgba(255,255,255,0.97), rgba(255,255,255,0.97)),
    url('https://www.transparenttextures.com/patterns/white-marble.png');
  position: relative;
  border: 1px solid #D4AF37; 
  border-radius: 2px;
  box-shadow: 0 15px 45px rgba(138, 106, 36, 0.15) !important; /* Đổ bóng sâu, sang trọng */
}

/* Hoa văn viền vàng kép chuẩn VIP */
.summary-card-light::before {
    content: '';
    position: absolute;
    top: 5px; left: 5px; right: 5px; bottom: 5px;
    border: 1px solid rgba(212, 175, 55, 0.4); 
    pointer-events: none;
    z-index: 1;
}

.card-inner-light { position: relative; z-index: 2; }
.light-divider { height: 1px; background: linear-gradient(90deg, transparent, rgba(181, 148, 67, 0.5), transparent); }

/* Nút Bấm VIP Royal Gold */
.btn-royal-gold {
  background: linear-gradient(135deg, #B59443 0%, #E5C762 50%, #B59443 100%);
  color: #1a1510 !important; 
  font-weight: 800; 
  border: 1px solid rgba(255,255,255,0.4);
  border-radius: 2px;
  box-shadow: 0 4px 15px rgba(181, 148, 67, 0.4), inset 0 1px 0 rgba(255,255,255,0.5); /* Inner glow */
  transition: all 0.4s ease; 
  cursor: pointer;
}
.btn-royal-gold:hover {
  transform: translateY(-2px);
  background: linear-gradient(135deg, #D4AF37 0%, #F5DE88 50%, #D4AF37 100%);
  box-shadow: 0 8px 25px rgba(181, 148, 67, 0.6), inset 0 1px 0 rgba(255,255,255,0.8);
}

/* ---------------------------------
   PHẦN BẢO MẬT (SECURITY SECTION)
--------------------------------- */
.royal-ornament {
    font-size: 28px;
    line-height: 1;
    filter: drop-shadow(0 2px 2px rgba(181, 148, 67, 0.3));
}

.security-text-royal {
    font-size: 11px; /* Kích thước tinh tế */
    opacity: 0.9; 
}

@keyframes float-subtle { 0% { transform: translateY(0px); } 50% { transform: translateY(-3px); } 100% { transform: translateY(0px); } }
.animate-float-subtle { animation: float-subtle 4s ease-in-out infinite; }
</style>