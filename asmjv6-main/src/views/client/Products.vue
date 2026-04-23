<template>
  <div class="luxury-collection-page dark-royal-theme custom-scrollbar-container">
    <div class="container-custom py-5 mt-4">
      
      <div class="text-center mb-5 pb-3" data-aos="fade-down">
        <div class="logo-wrapper mx-auto mb-2" style="width:fit-content;">
            <i class="bi bi-crown-fill gold-icon mb-1 fs-1"></i>
            <div class="brand-text-box">
                <span class="gold-text-gradient cinzel-font display-5 fw-bold letter-spacing-1">GOLDEN EMPIRE</span>
                <span class="sub-text montserrat-font letter-spacing-4 text-gradient-gold">BỘ SƯU TẬP TÔN QUÝ</span>
            </div>
        </div>
        <div class="divider-royal-gold mx-auto my-3"></div>
      </div>

      <div class="royal-filter-bar dark-marble-bg luxury-shadow border-gold-marble mb-5" data-aos="fade-up" data-aos-delay="100">
        <div class="row align-items-center justify-content-between g-3 g-lg-4 px-3">
          
          <div class="col-lg-9 d-flex flex-wrap gap-2 gap-xl-3 align-items-center">
            <span class="fw-bold small text-uppercase letter-spacing-1 montserrat-font gold-text">
                <i class="bi bi-funnel-fill me-1"></i> BỘ LỌC
            </span>
            
            <div class="filter-item">
              <select v-model="filters.categoryId" class="royal-select montserrat-font" @change="applyFilters">
                <option value="">THƯƠNG HIỆU (TẤT CẢ)</option>
                <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.name }}</option>
              </select>
            </div>
            
            <div class="filter-item">
              <select v-model="filters.priceRange" class="royal-select montserrat-font" @change="applyFilters">
                <option value="">MỨC GIÁ (TẤT CẢ)</option>
                <option value="under100">DƯỚI 100 TRIỆU</option>
                <option value="100to300">100 - 300 TRIỆU</option>
                <option value="over300">TRÊN 300 TRIỆU</option>
              </select>
            </div>
            
            <div class="filter-item">
              <select v-model="filters.sort" class="royal-select montserrat-font" @change="applyFilters">
                <option value="newest">SẮP XẾP: MỚI NHẤT</option>
                <option value="price-asc">GIÁ: TĂNG DẦN</option>
                <option value="price-desc">GIÁ: GIẢM DẦN</option>
              </select>
            </div>
          </div>
          
          <div class="col-lg-3">
            <div class="royal-search">
              <input type="text" v-model="filters.keyword" class="royal-search-input montserrat-font" placeholder="Tìm kiếm tuyệt tác..." @keyup.enter="applyFilters">
              <i class="bi bi-search gold-text thin-icon" @click="applyFilters" style="cursor:pointer;"></i>
            </div>
          </div>
          
        </div>
      </div>

      <div class="product-grid-bg dark-marble-bg border-gold-marble">
        
        <div v-if="isLoading" class="d-flex justify-content-center align-items-center py-5 my-5" style="min-height: 40vh;">
          <div class="spinner-grow gold-text" role="status" style="width: 3rem; height: 3rem;"></div>
        </div>

        <div v-else>
          <div v-if="products.length === 0" class="text-center py-5 my-5 empty-state" data-aos="fadeIn">
            <i class="bi bi-watch-fill display-1 gold-text opacity-50 mb-4 animate-float"></i>
            <p class="text-light mb-4 cinzel-font text-uppercase letter-spacing-1 fw-bold fs-5">Rất tiếc, không có mẫu đồng hồ nào khớp với tìm kiếm của quý khách.</p>
            <button @click="resetFilters" class="btn-royal-gold px-5 py-3 rounded-0 text-uppercase fw-bold letter-spacing-1 montserrat-font">Xóa bộ lọc</button>
          </div>

          <div v-else class="row row-cols-1 row-cols-sm-2 row-cols-md-3 row-cols-lg-4 g-4 g-xl-5">
            <div class="col" v-for="p in products" :key="p.id" data-aos="fade-up">
              
              <div class="product-card h-100">
                
                <div class="badge-luxury badge-sale" v-if="isSaleActive(p)">SALE {{ p.discount }}%</div>
                <div class="badge-luxury badge-hot" v-else>NEW</div>
                
                <div class="img-wrap">
                  <router-link :to="`/product/${p.id}`" class="d-block w-100 h-100">
                    <img :src="`http://localhost:8080/images/${p.imageUrl}`" class="product-img" :alt="p.name" @error="handleImageError">
                  </router-link>

                  <div v-if="isSaleActive(p)" class="flash-sale-timer shadow-lg">
                    <div class="timer-item" v-if="getCountdown(p.discountEnd).d > 0">
                      <span class="t-val">{{ getCountdown(p.discountEnd).d }}</span>
                      <span class="t-lbl">NGÀY</span>
                    </div>
                    <span class="timer-colon" v-if="getCountdown(p.discountEnd).d > 0">:</span>
                    
                    <div class="timer-item">
                      <span class="t-val">{{ getCountdown(p.discountEnd).h }}</span>
                      <span class="t-lbl">GIỜ</span>
                    </div>
                    <span class="timer-colon">:</span>
                    <div class="timer-item">
                      <span class="t-val">{{ getCountdown(p.discountEnd).m }}</span>
                      <span class="t-lbl">PHÚT</span>
                    </div>
                    <span class="timer-colon">:</span>
                    <div class="timer-item">
                      <span class="t-val text-gold">{{ getCountdown(p.discountEnd).s }}</span>
                      <span class="t-lbl text-gold">GIÂY</span>
                    </div>
                  </div>

                  <div class="quick-view-overlay">
                    <router-link :to="`/product/${p.id}`" class="btn btn-discover text-uppercase fw-bold letter-spacing-1 font-heading">Khám Phá</router-link>
                  </div>
                </div>
                
                <div class="card-info text-center pt-4">
                  <span class="brand-label montserrat-font text-gold-dark">{{ p.brand || 'EXCLUSIVE' }}</span>
                  <router-link :to="`/product/${p.id}`" class="product-title serif-font fw-bold">{{ p.name }}</router-link>
                  
                  <div class="price-wrapper mt-3">
                    <template v-if="isSaleActive(p)">
                      <span class="price-text text-danger fw-bold font-heading fs-5">{{ formatPrice(calculateSalePrice(p.price, p.discount)) }}</span>
                      <span class="old-price small text-decoration-line-through text-muted ms-2">{{ formatPrice(p.price) }}</span>
                    </template>
                    <template v-else>
                      <span class="price-text gold-text fw-bold font-heading fs-5">{{ formatPrice(p.price) }}</span>
                    </template>
                  </div>
                </div>

              </div>
            </div>
          </div>

        </div>
      </div> 

    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, onUnmounted, nextTick } from 'vue';
import api from '@/api/index';
import AOS from 'aos';
import 'aos/dist/aos.css';

interface Category { id: number; name: string; }
interface Product { id: number; name: string; brand: string; price: number; discount?: number; discountStart?: string; discountEnd?: string; imageUrl: string; }

const categories = ref<Category[]>([]);
const products = ref<Product[]>([]);
const isLoading = ref(true);

const filters = reactive({ categoryId: '', priceRange: '', sort: 'newest', keyword: '' });

const nowRef = ref(new Date());
let timerInterval: any = null;

const fetchProducts = async () => {
  isLoading.value = true;
  try {
    const res = await api.get('/products', { params: filters });
    products.value = res.data.products || [];
    categories.value = res.data.categories || [];
    await nextTick();
    AOS.refresh();
  } catch (error) {
    console.error("Lỗi khi tải dữ liệu:", error);
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  AOS.init({ offset: 50, duration: 800, easing: 'ease-out-cubic', once: true });
  fetchProducts();
  timerInterval = setInterval(() => { nowRef.value = new Date(); }, 1000);
});

onUnmounted(() => {
  if (timerInterval) clearInterval(timerInterval);
});

const applyFilters = () => { fetchProducts(); };

const resetFilters = () => {
  filters.categoryId = ''; filters.priceRange = ''; filters.sort = 'newest'; filters.keyword = '';
  applyFilters();
};

const formatPrice = (val: number) => new Intl.NumberFormat('vi-VN').format(val) + ' ₫';

const handleImageError = (e: any) => { e.target.src = 'https://via.placeholder.com/300x400?text=GOLDEN+EMPIRE'; };

const calculateSalePrice = (price: number, discount?: number) => { return price * (1 - (discount || 0) / 100); };

const parseJavaDate = (str?: string) => {
  if (!str) return new Date(0);
  if (str.includes('T')) return new Date(str);
  const [datePart, timePart] = str.split(' ');
  if (!datePart || !timePart) return new Date(0);
  const [d, m, y] = datePart.split('/');
  return new Date(`${y}-${m}-${d}T${timePart}`);
};

const isSaleActive = (p: Product) => {
  if (!p.discount || p.discount <= 0 || !p.discountStart || !p.discountEnd) return false;
  const start = parseJavaDate(p.discountStart);
  const end = parseJavaDate(p.discountEnd);
  return nowRef.value >= start && nowRef.value <= end;
};

const getCountdown = (endDateStr?: string) => {
  if (!endDateStr) return { d: 0, h: '00', m: '00', s: '00' };
  const end = parseJavaDate(endDateStr);
  const diff = end.getTime() - nowRef.value.getTime();
  if (diff <= 0) return { d: 0, h: '00', m: '00', s: '00' }; 

  const d = Math.floor(diff / (1000 * 60 * 60 * 24));
  const h = Math.floor((diff / (1000 * 60 * 60)) % 24);
  const m = Math.floor((diff / 1000 / 60) % 60);
  const s = Math.floor((diff / 1000) % 60);

  return { d: d > 0 ? d : 0, h: h.toString().padStart(2, '0'), m: m.toString().padStart(2, '0'), s: s.toString().padStart(2, '0') };
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@700;900&family=Montserrat:wght@400;500;600;700;800&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap');

/* ==========================================
   DARK ROYAL LUXURY THEME
========================================== */
.luxury-collection-page.dark-royal-theme { 
  background-color: #0a0a0a; /* Nền trang đen tuyền */
  color: #e0e0e0; 
  min-height: 100vh;
}
.container-custom { max-width: 1400px; margin: 0 auto; padding: 0 15px; }

.cinzel-font { font-family: 'Cinzel', serif; }
.montserrat-font { font-family: 'Montserrat', sans-serif; }
.serif-font { font-family: 'Playfair Display', serif; }

.gold-text { color: #d4af37 !important; }
.text-gold-dark { color: #a07822 !important; }
.letter-spacing-1 { letter-spacing: 1px; }
.letter-spacing-4 { letter-spacing: 4px; }
.thin-icon { -webkit-text-stroke: 0.5px; font-weight: bold; }

.divider-royal-gold { width: 100px; height: 1px; background: rgba(212, 175, 55, 0.4); margin: 25px auto; }

/* Gradient Vàng Kim Trầm */
.gold-text-gradient {
    background: linear-gradient(to bottom, #f3e5ab 0%, #d4af37 40%, #8b6914 100%);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    filter: drop-shadow(0px 4px 6px rgba(0,0,0,0.8));
}
.text-gradient-gold {
    background: linear-gradient(to right, #aa771c, #d4af37, #aa771c);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}

/* Nền Vân Đá Đen (Dark Marble) */
.dark-marble-bg { 
  background-color: #111111;
  background-image: 
    linear-gradient(rgba(17, 17, 17, 0.92), rgba(17, 17, 17, 0.92)),
    url('https://www.transparenttextures.com/patterns/stardust.png'); 
  background-size: auto;
}
.border-gold-marble { border: 1px solid rgba(212, 175, 55, 0.25) !important; box-shadow: 0 10px 30px rgba(0,0,0,0.5); }

/* ---------------------------------
   BỘ LỌC HOÀNG GIA ĐEN
--------------------------------- */
.royal-filter-bar { padding: 15px 20px; border-radius: 2px; }
.royal-select {
  border: 1px solid rgba(212, 175, 55, 0.3); border-radius: 0px; padding: 10px 15px; 
  font-size: 0.8rem; font-weight: 700; color: #d4af37; background-color: #1a1a1a; 
  cursor: pointer; transition: 0.3s; text-transform: uppercase; letter-spacing: 1px;
}
.royal-select:focus { outline: none; border-color: #d4af37; box-shadow: 0 0 0 1px #d4af37; }
.royal-select option { background-color: #111; color: #d4af37; }

.royal-search { display: flex; align-items: center; border: 1px solid rgba(212, 175, 55, 0.3); padding: 5px 15px; background: #1a1a1a; }
.royal-search-input { border: none; background: transparent; width: 100%; font-size: 0.85rem; font-weight: 500; color: #fff; outline: none;}
.royal-search-input::placeholder { color: #888; }

/* ---------------------------------
   KHU VỰC SẢN PHẨM & PRODUCT CARD ĐEN
--------------------------------- */
.product-grid-bg { padding: 50px; border-radius: 2px; }

.product-card { 
  background: #151515; /* Thẻ màu đen sậm */
  border: 1px solid rgba(212, 175, 55, 0.2); 
  border-radius: 0; 
  overflow: hidden; 
  transition: all 0.5s ease; 
  position: relative; 
}
.product-card:hover { 
  border-color: #d4af37;
  box-shadow: 0 15px 40px rgba(212, 175, 55, 0.15); 
  transform: translateY(-5px); 
}

/* Badges */
.badge-luxury { 
  position: absolute; top: 12px; left: 12px; font-family: 'Montserrat', sans-serif; font-size: 10px; font-weight: 800; padding: 6px 14px; z-index: 10; text-transform: uppercase; letter-spacing: 1px;
}
.badge-hot { background-color: #d4af37; color: #111; }
.badge-sale { background-color: #8b0000; color: #fff; border: 1px solid rgba(255,255,255,0.2);}

/* Hình ảnh (Nền sáng để tôn đồng hồ) */
.img-wrap { height: 320px; background-color: #fdfbf7; display: flex; align-items: center; justify-content: center; padding: 20px; position: relative; overflow: hidden; }
.product-img { max-height: 100%; max-width: 100%; transition: transform 0.8s ease; mix-blend-mode: multiply; }
.product-card:hover .product-img { transform: scale(1.08); }

/* Đếm ngược Flash Sale */
.flash-sale-timer {
  position: absolute; bottom: 15px; left: 50%; transform: translateX(-50%); 
  background: rgba(10, 10, 10, 0.95); border: 1px solid rgba(212, 175, 55, 0.6); 
  border-radius: 0; padding: 6px 14px; display: flex; align-items: center; color: #fff; z-index: 15; white-space: nowrap; transition: 0.3s ease;
}
.product-card:hover .flash-sale-timer { opacity: 0; pointer-events: none; }
.timer-item { display: flex; flex-direction: column; align-items: center; justify-content: center; min-width: 25px; }
.timer-item .t-val { font-size: 14px; font-weight: 800; font-family: 'Montserrat', sans-serif; line-height: 1.1; color: #fff;}
.timer-item .t-lbl { font-size: 7px; text-transform: uppercase; letter-spacing: 1px; color: #a0a0a0; margin-top: 2px; }
.timer-colon { font-size: 12px; font-weight: bold; margin: 0 4px; color: #777; align-self: flex-start; padding-top: 2px; }

/* Nút Quick View Hover */
.quick-view-overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.4); display: flex; align-items: center; justify-content: center; transition: all 0.4s ease; opacity: 0; z-index: 20; }
.product-card:hover .quick-view-overlay { opacity: 1; }
.btn-discover {
  background: rgba(20,20,20,0.9); color: #d4af37; border: 1px solid #d4af37; text-decoration: none; border-radius: 0; font-size: 0.8rem; padding: 12px 30px; transition: 0.3s;
}
.btn-discover:hover { background: #d4af37; color: #111; }

/* Thông tin thẻ (Nền đen, hoa văn vàng) */
.card-info { padding: 30px 20px; text-align: center; background: #151515; position: relative; }

/* SVG Họa tiết khung 4 góc màu vàng */
.card-info::before {
    content: '';
    position: absolute;
    top: 5px; left: 5px; right: 5px; bottom: 5px;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='100%25' height='100%25'%3E%3Crect x='6' y='6' width='calc(100%25 - 12px)' height='calc(100%25 - 12px)' fill='none' stroke='%23d4af37' stroke-width='1' stroke-opacity='0.5'/%3E%3Ccircle cx='6' cy='6' r='3' fill='none' stroke='%23d4af37' stroke-width='1' stroke-opacity='0.8'/%3E%3Ccircle cx='calc(100%25 - 6px)' cy='6' r='3' fill='none' stroke='%23d4af37' stroke-width='1' stroke-opacity='0.8'/%3E%3Ccircle cx='6' cy='calc(100%25 - 6px)' r='3' fill='none' stroke='%23d4af37' stroke-width='1' stroke-opacity='0.8'/%3E%3Ccircle cx='calc(100%25 - 6px)' cy='calc(100%25 - 6px)' r='3' fill='none' stroke='%23d4af37' stroke-width='1' stroke-opacity='0.8'/%3E%3C/svg%3E");
    background-size: 100% 100%;
    pointer-events: none;
    z-index: 1;
}

.brand-label { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 2.5px; margin-bottom: 10px; display: block; position: relative; z-index: 2; }
.product-title { display: block; color: #f0f0f0; font-size: 1.15rem; text-decoration: none; margin-bottom: 12px; line-height: 1.3; font-style: italic; position: relative; z-index: 2; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; transition: color 0.3s; }
.product-title:hover { color: #d4af37; }

.price-wrapper { position: relative; z-index: 2; }
.price-text { letter-spacing: 0.5px; }
.old-price { font-weight: 500; color: #777 !important; }
.text-danger { color: #ff4d4d !important; } /* Sáng hơn trên nền đen */

/* Nút Xóa bộ lọc */
.btn-royal-gold {
  background: linear-gradient(135deg, #aa771c 0%, #d4af37 50%, #8b6914 100%);
  color: #111 !important; border: 1px solid #f3e5ab; transition: 0.4s ease;
}
.btn-royal-gold:hover {
  background: linear-gradient(135deg, #f3e5ab 0%, #d4af37 50%, #aa771c 100%);
  transform: translateY(-2px); box-shadow: 0 10px 25px rgba(212, 175, 55, 0.4);
}

@keyframes float { 0% { transform: translateY(0px); } 50% { transform: translateY(-10px); } 100% { transform: translateY(0px); } }
.animate-float { animation: float 4s ease-in-out infinite; }

/* Responsive Mobile */
@media (max-width: 991px) {
    .filter-item { width: 100%; }
    .product-grid-bg { padding: 30px 15px; }
    .img-wrap { height: 260px; }
}
@media (max-width: 575px) {
    .brand-text-box span:first-child { font-size: 1.5rem; }
    .brand-text-box span:last-child { font-size: 0.6rem; letter-spacing: 2px;}
    .product-name { font-size: 1rem; }
}
</style>