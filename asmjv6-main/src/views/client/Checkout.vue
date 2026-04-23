<template>
  <div class="luxury-checkout-page light-royal-theme custom-scrollbar-container">
    <div class="container py-5">
      
      <div class="text-center mb-5 mt-2" data-aos="fade-down">
        <h2 class="royal-font fw-bold text-uppercase letter-spacing-2 mb-2 gold-text-gradient text-glow">Thanh Toán</h2>
        <div class="divider-royal mx-auto my-3"></div>
        <p class="text-muted-dark letter-spacing-1 small montserrat-font fw-medium">Hoàn tất thông tin để sở hữu tuyệt tác của bạn</p>
      </div>

      <form @submit.prevent="submitOrder">
        <div class="row g-5">
          
          <div class="col-lg-7" data-aos="fade-right">
            
            <div class="card luxury-card border-gold-subtle shadow-lg rounded-1 p-4 p-lg-5 mb-5 bg-white">
              <h5 class="royal-font fw-bold mb-4 text-uppercase border-bottom border-gold-subtle pb-3 text-dark-wood">
                <i class="bi bi-geo-alt gold-text me-2"></i>Thông tin giao dịch
              </h5>
              <div class="row g-4 montserrat-font">
                <div class="col-md-6">
                  <label class="form-label fw-bold small text-gold-dark text-uppercase letter-spacing-1">Họ và tên</label>
                  <div class="input-group custom-input-group luxury-input">
                    <span class="input-group-text"><i class="bi bi-person"></i></span>
                    <input type="text" v-model="order.fullName" class="form-control py-2" placeholder="Tên người nhận..." required>
                  </div>
                </div>
                <div class="col-md-6">
                  <label class="form-label fw-bold small text-gold-dark text-uppercase letter-spacing-1">Số điện thoại</label>
                  <div class="input-group custom-input-group luxury-input">
                    <span class="input-group-text"><i class="bi bi-telephone"></i></span>
                    <input type="text" v-model="order.phoneNumber" class="form-control py-2" placeholder="09xx..." required>
                  </div>
                </div>
                <div class="col-12">
                  <label class="form-label fw-bold small text-gold-dark text-uppercase letter-spacing-1">Địa chỉ nhận hàng</label>
                  <div class="input-group custom-input-group luxury-input mb-3">
                    <span class="input-group-text"><i class="bi bi-map"></i></span>
                    <input type="text" v-model="order.address" class="form-control py-2 fw-medium text-dark-wood" placeholder="Số nhà, đường, phường/xã..." required>
                  </div>
                  
                  <div class="map-wrapper luxury-shadow-sm mt-3 mb-2 position-relative rounded-1 overflow-hidden border border-gold-subtle">
                    
                    <div class="position-absolute top-0 start-0 w-100 p-3" style="z-index: 400;">
                      <div class="input-group luxury-map-search shadow-sm bg-white rounded-1">
                        <input type="text" v-model="mapSearchQuery" @keyup.enter.prevent="searchMap" class="form-control border-0 py-2 ps-3 fw-medium" placeholder="Nhập địa chỉ và nhấn Enter để ghim...">
                        <button type="button" @click.prevent="searchMap" class="input-group-text bg-white border-0 cursor-pointer btn-search-map">
                            <i class="bi bi-search gold-text"></i>
                        </button>
                      </div>
                    </div>
                    
                    <div v-if="mapLoading" class="position-absolute top-0 start-0 w-100 h-100 d-flex justify-content-center align-items-center bg-white bg-opacity-75" style="z-index: 500;">
                      <div class="spinner-border gold-text" role="status"></div>
                    </div>
                    
                    <div id="delivery-map" style="width: 100%; height: 350px; z-index: 1;"></div>
                  </div>
                  <p class="small text-muted-dark font-italic mb-0"><i class="bi bi-info-circle me-1"></i> Tìm kiếm hoặc di chuyển ghim màu vàng để hệ thống tự động trích xuất địa chỉ.</p>
                </div>
                <div class="col-12 mt-4">
                  <label class="form-label fw-bold small text-gold-dark text-uppercase letter-spacing-1">Ghi chú (Tùy chọn)</label>
                  <textarea v-model="order.note" class="form-control custom-textarea luxury-input" rows="3" placeholder="Yêu cầu đặc biệt về thời gian giao hàng, gói quà, bảo mật..."></textarea>
                </div>
              </div>
            </div>

            <div class="card luxury-card border-gold-subtle shadow-lg rounded-1 p-4 p-lg-5 bg-white">
              <h5 class="royal-font fw-bold mb-4 text-uppercase border-bottom border-gold-subtle pb-3 text-dark-wood">
                <i class="bi bi-shield-check gold-text me-2"></i>Phương thức thanh toán
              </h5>
              <div class="d-flex flex-column gap-3 montserrat-font">
                
                <div>
                  <input type="radio" v-model="order.paymentMethod" id="cod" value="COD" class="payment-check">
                  <label class="payment-label w-100" for="cod">
                    <div class="payment-option rounded-1 p-3 p-md-4 d-flex align-items-center">
                      <div class="icon-wrapper me-4">
                        <i class="bi bi-cash-stack fs-2"></i>
                      </div>
                      <div>
                        <h6 class="fw-bold mb-1 text-uppercase letter-spacing-1 text-dark-wood">Thanh toán khi nhận hàng (COD)</h6>
                        <small class="text-muted-dark">Thanh toán bằng tiền mặt khi chuyên viên giao hàng tận nơi.</small>
                      </div>
                    </div>
                  </label>
                </div>
                
                <div>
                  <input type="radio" v-model="order.paymentMethod" id="banking" value="BANKING" class="payment-check">
                  <label class="payment-label w-100" for="banking">
                    <div class="payment-option rounded-1 p-3 p-md-4 d-flex align-items-center">
                      <div class="icon-wrapper me-4">
                        <i class="bi bi-bank fs-2"></i>
                      </div>
                      <div>
                        <h6 class="fw-bold mb-1 text-uppercase letter-spacing-1 text-dark-wood">Chuyển khoản / Quét mã QR</h6>
                        <small class="text-muted-dark">Thanh toán bảo mật tự động xác nhận qua cổng PayOS.</small>
                      </div>
                    </div>
                  </label>
                </div>

              </div>
            </div>
          </div>

          <div class="col-lg-5" data-aos="fade-left">
            <div class="summary-card-light sticky-top" style="top: 100px; z-index: 1;">
              <div class="card-inner-light p-4 p-lg-5">
                <h5 class="royal-font fw-bold text-center text-uppercase letter-spacing-2 mb-4 border-bottom border-gold-subtle pb-3 gold-text">Kiện hàng hoàng gia</h5>
                
                <div class="card-body p-0 mt-3 montserrat-font">
                  
                  <div v-for="item in checkoutItems" :key="item.productId" class="d-flex align-items-center mb-4 pb-4 light-divider">
                    <div class="position-relative img-container-light bg-white luxury-shadow-sm p-1">
                      <img :src="getImageUrl(item.imageUrl)" class="img-fluid product-img" style="width: 70px; height: 70px; object-fit: contain; mix-blend-mode: multiply;" @error="handleImageError">
                      <span class="position-absolute top-0 start-100 translate-middle badge rounded-circle bg-dark-wood text-white border border-gold" style="width: 24px; height: 24px; display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: bold;">
                        {{ item.quantity }}
                      </span>
                    </div>
                    <div class="ms-4 flex-grow-1">
                      <h6 class="fw-bold mb-1 text-dark-wood text-truncate royal-font font-italic fs-5" style="max-width: 150px;">{{ item.name }}</h6>
                      <small class="text-gold-dark letter-spacing-1 fw-bold">{{ formatPrice(item.price) }}</small>
                    </div>
                    <span class="fw-bold text-end text-dark-wood fs-6">{{ formatPrice(item.price * item.quantity) }}</span>
                  </div>

                  <div class="d-flex justify-content-between align-items-center mt-2 mb-4">
                    <span class="text-uppercase fw-bold letter-spacing-1 text-muted-dark">Đặc quyền vận chuyển</span>
                    <span class="premium-free-text text-uppercase small">Premium Free</span>
                  </div>

                  <div class="d-flex justify-content-between align-items-center mt-4 mb-5 pt-4 border-top border-gold-subtle">
                    <span class="fs-6 fw-bold text-uppercase letter-spacing-1 text-dark-wood">Tổng giá trị</span>
                    <div class="text-end">
                      <span class="fs-4 fw-bold royal-font gold-text">{{ formatPrice(checkoutTotal) }}</span>
                    </div>
                  </div>

                  <button type="submit" class="btn-royal-gold w-100 btn-lg rounded-1 py-3 text-uppercase letter-spacing-1 montserrat-font" :disabled="checkoutItems.length === 0 || isSubmitting">
                    <span v-if="isSubmitting" class="spinner-border spinner-border-sm me-2"></span>
                    <span v-else><i class="bi bi-lock-fill me-2"></i> Xác nhận Đặt hàng</span>
                  </button>
                  
                  <div class="text-center mt-5 pb-2 pt-2 position-relative">
                    <div class="royal-ornament gold-text-gradient mb-2">⚜</div>
                    <p class="security-text-royal text-gold-dark mb-0 text-uppercase letter-spacing-2 fw-bold">
                        Bảo mật bởi Golden Empire Vault
                    </p>
                  </div>

                </div>
              </div>
            </div>
          </div>
          
        </div>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, computed } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { useCartStore } from '@/stores/cartStore'; 
import api from '@/api/index';

const route = useRoute();
const router = useRouter();
const cartStore = useCartStore();

const isSubmitting = ref(false);
const order = reactive({ fullName: '', phoneNumber: '', address: '', note: '', paymentMethod: 'COD' });

// --- BIẾN CHO BẢN ĐỒ MIỄN PHÍ ---
const mapSearchQuery = ref('');
const mapLoading = ref(false);
let map: any = null;
let marker: any = null;
// ---------------------------------

const checkoutItems = computed(() => {
  if (route.query.type === 'buynow') {
    const item = sessionStorage.getItem('buyNowItem');
    return item ? JSON.parse(item) : [];
  }
  return cartStore.items;
});

const checkoutTotal = computed(() => {
  return checkoutItems.value.reduce((total: number, item: any) => total + (item.price * item.quantity), 0);
});

const getUserEmail = () => {
  try {
    let email = localStorage.getItem('user') || localStorage.getItem('email');
    if (email) {
      email = email.replace(/"/g, ''); 
      return email;
    }
  } catch (e) { return ''; }
  return '';
};

// --- LOGIC BẢN ĐỒ MIỄN PHÍ (LEAFLET + OPENSTREETMAP) ---
const loadLeafletScript = () => {
  return new Promise<any>((resolve) => {
    if ((window as any).L) return resolve((window as any).L);
    
    const link = document.createElement('link');
    link.rel = 'stylesheet';
    link.href = 'https://unpkg.com/leaflet@1.9.4/dist/leaflet.css';
    document.head.appendChild(link);

    const script = document.createElement('script');
    script.src = 'https://unpkg.com/leaflet@1.9.4/dist/leaflet.js';
    script.onload = () => resolve((window as any).L);
    document.head.appendChild(script);
  });
};

const initMap = async () => {
  const L = await loadLeafletScript();
  
  // Tọa độ mặc định (Quy Nhơn, Bình Định)
  const defaultLat = 13.7743;
  const defaultLng = 109.2195;

  map = L.map('delivery-map').setView([defaultLat, defaultLng], 15);
  
  // Nguồn bản đồ chuẩn
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© OpenStreetMap',
    maxZoom: 19
  }).addTo(map);

  // Icon ghim Hoàng Gia màu vàng
  const goldIcon = new L.Icon({
    iconUrl: 'https://raw.githubusercontent.com/pointhi/leaflet-color-markers/master/img/marker-icon-2x-gold.png',
    shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.7/images/marker-shadow.png',
    iconSize: [25, 41], iconAnchor: [12, 41], popupAnchor: [1, -34], shadowSize: [41, 41]
  });

  marker = L.marker([defaultLat, defaultLng], { draggable: true, icon: goldIcon }).addTo(map);

  // Sự kiện khi kéo thả ghim xong -> Lấy địa chỉ
  marker.on('dragend', async () => {
    const pos = marker.getLatLng();
    await fetchAddressFromCoords(pos.lat, pos.lng);
  });

  // Sự kiện khi click lên bản đồ -> Chuyển ghim & lấy địa chỉ
  map.on('click', async (e: any) => {
    marker.setLatLng(e.latlng);
    await fetchAddressFromCoords(e.latlng.lat, e.latlng.lng);
  });
};

// Hàm chuyển Đổi Tọa Độ -> Tên Địa Chỉ (Reverse Geocoding)
const fetchAddressFromCoords = async (lat: number, lon: number) => {
  mapLoading.value = true;
  try {
    const res = await fetch(`https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lon}&accept-language=vi`);
    const data = await res.json();
    if (data && data.display_name) {
      order.address = data.display_name; // Điền địa chỉ vào ô input
      mapSearchQuery.value = data.display_name;
    }
  } catch (error) {
    console.error("Lỗi lấy địa chỉ bản đồ:", error);
  } finally {
    mapLoading.value = false;
  }
};

// Hàm Tìm Kiếm Địa Điểm Thông Minh (Tự động loại bỏ số nhà nếu không tìm thấy)
const searchMap = async () => {
  if (!mapSearchQuery.value) return;
  mapLoading.value = true;
  
  try {
    let query = mapSearchQuery.value;
    
    // Bước 1: Thử tìm chính xác toàn bộ chuỗi
    let res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(query)}&accept-language=vi&countrycodes=vn`);
    let data = await res.json();
    
    // Bước 2: Cơ chế dự phòng - Nếu không thấy, cắt bỏ cụm từ đầu tiên (thường là số nhà) để tìm tên đường
    if (!data || data.length === 0) {
      const fallbackQuery = query.replace(/^[\w\d/]+\s+/, '').trim();
      if(fallbackQuery !== query && fallbackQuery.length > 0) {
          res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(fallbackQuery)}&accept-language=vi&countrycodes=vn`);
          data = await res.json();
      }
    }

    if (data && data.length > 0) {
      const { lat, lon } = data[0];
      const newPos = [parseFloat(lat), parseFloat(lon)];
      
      map.setView(newPos, 16); 
      marker.setLatLng(newPos); 
      
      // Quan trọng: Ghi đè địa chỉ bạn nhập vào ô form (kể cả số nhà)
      order.address = mapSearchQuery.value; 
      
    } else {
      alert("Hệ thống chưa định vị được khu vực này. Quý khách vui lòng tìm tên Đường/Phường, sau đó di chuyển ghim nhé!");
    }
  } catch (error) {
    console.error("Lỗi tìm kiếm:", error);
  } finally {
    mapLoading.value = false;
  }
};
// ------------------------------------------------

onMounted(async () => {
  if (checkoutItems.value.length === 0) {
    alert("Không có sản phẩm nào để thanh toán!");
    router.push('/cart');
    return;
  }
  
  const emailParam = getUserEmail();
  if (emailParam) {
    try {
      const res = await api.get(`/orders/user-info?email=${encodeURIComponent(emailParam)}`);
      if (res.data && res.data.fullName) {
        order.fullName = res.data.fullName || '';
        order.phoneNumber = res.data.phoneNumber || '';
        order.address = res.data.address || '';
      }
    } catch (error) {
      console.error("Lỗi lấy thông tin người dùng:", error);
    }
  }

  // Khởi động bản đồ
  setTimeout(() => {
     initMap();
  }, 100);
});

const formatPrice = (val: number) => new Intl.NumberFormat('vi-VN').format(val) + ' ₫';

const getImageUrl = (img: string) => {
  if (!img) return 'https://via.placeholder.com/80?text=VIP';
  if (img.startsWith('http')) return img;
  return `http://localhost:8080/images/${img}`; 
};

const handleImageError = (e: any) => {
  e.target.src = 'https://via.placeholder.com/80?text=VIP';
};

const submitOrder = async () => {
  isSubmitting.value = true;
  const emailParam = getUserEmail();
  
  const payload = {
    fullName: order.fullName,
    phoneNumber: order.phoneNumber,
    address: order.address,
    note: order.note,
    paymentMethod: order.paymentMethod,
    items: checkoutItems.value.map((item: any) => ({
      productId: item.productId,
      name: item.name,
      price: item.price,
      quantity: item.quantity,
      imageUrl: item.imageUrl
    }))
  };

  try {
    const res = await api.post(`/orders/checkout?email=${encodeURIComponent(emailParam)}`, payload);
    const orderId = res.data.orderId;
    
    if (order.paymentMethod === 'BANKING') {
      try {
        const payRes = await api.post(`/orders/${orderId}/pay`);
        if (payRes.data && payRes.data.url) {
          clearDataAfterOrder();
          window.location.href = payRes.data.url; 
          return;
        }
      } catch (err) {
        console.error("Lỗi gọi PayOS:", err);
        alert("Có lỗi khi tạo link thanh toán, vui lòng thanh toán sau trong trang chi tiết đơn hàng.");
      }
    }

    clearDataAfterOrder(); 
    alert("Đã đặt hàng thành công! Mã kiện hàng của quý khách: #" + (orderId || 'xxx'));
    router.push('/orders'); 
    
  } catch (error) {
    console.error("Lỗi đặt hàng:", error);
    alert("Có lỗi xảy ra khi thiết lập kiện hàng. Vui lòng kiểm tra lại kết nối!");
  } finally {
    isSubmitting.value = false;
  }
};

const clearDataAfterOrder = () => {
  if (route.query.type === 'buynow') {
    sessionStorage.removeItem('buyNowItem');
  } else {
    cartStore.clearCart();
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&family=Playfair+Display:ital,wght@0,600;0,700;0,900;1,600&display=swap');

/* ==========================================
   THEME: BẠCH KIM HOÀNG GIA - VIP CHECKOUT
========================================== */
.luxury-checkout-page.light-royal-theme { 
  background-color: #FAF9F5; 
  color: #2C2519; 
  min-height: 100vh;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.royal-font { font-family: 'Playfair Display', serif; }
.montserrat-font { font-family: 'Montserrat', sans-serif; }

/* Colors & Gradients */
.gold-text-gradient {
    background: linear-gradient(to right, #9C7C38, #D4AF37, #9C7C38);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.text-glow { filter: drop-shadow(0 2px 4px rgba(212, 175, 55, 0.3)); }
.gold-text { color: #B59443 !important; }
.text-gold-dark { color: #8A6A24 !important; }
.text-dark-wood { color: #1a1510 !important; }
.text-muted-dark { color: #6A6051 !important; }
.bg-dark-wood { background-color: #1a1510 !important; }
.border-gold { border-color: #D4AF37 !important; }

.premium-free-text { color: #8B0000; font-weight: 800; letter-spacing: 1px; }
.letter-spacing-1 { letter-spacing: 1.5px; }
.letter-spacing-2 { letter-spacing: 2.5px; }

/* Borders & Dividers */
.border-gold-subtle { border-color: rgba(181, 148, 67, 0.25) !important; }
.luxury-shadow-sm { box-shadow: 0 4px 25px rgba(138, 106, 36, 0.08); }
.divider-royal { width: 80px; height: 3px; background: linear-gradient(to right, transparent, #D4AF37, transparent); }
.light-divider { border-bottom: 1px solid rgba(181, 148, 67, 0.2); }

/* Inputs (Giao hàng) - Luxury Version */
.luxury-input .input-group-text { 
    background-color: transparent; border: none; color: #B59443; 
    border-bottom: 1px solid rgba(181, 148, 67, 0.3); border-radius: 0;
}
.luxury-input .form-control { 
    border: none; background-color: transparent; box-shadow: none; 
    padding-left: 10px; font-size: 15px; color: #1a1510;
    border-bottom: 1px solid rgba(181, 148, 67, 0.3); border-radius: 0;
    transition: all 0.3s;
}
.luxury-input .form-control:focus {
    border-bottom: 1px solid #D4AF37;
}
.custom-textarea {
    border: 1px solid rgba(181, 148, 67, 0.3) !important;
    border-radius: 2px !important; padding: 15px !important;
}
.custom-textarea:focus { border-color: #D4AF37 !important; box-shadow: 0 0 10px rgba(212, 175, 55, 0.1) !important; }

/* --- CSS BẢN ĐỒ MIỄN PHÍ TÌM KIẾM --- */
.luxury-map-search {
  border: 1px solid rgba(212, 175, 55, 0.5);
}
.luxury-map-search input:focus {
  box-shadow: none !important;
}
.btn-search-map {
  transition: background-color 0.3s ease;
}
.btn-search-map:hover {
  background-color: #FAF9F5 !important;
}
/* Filter để làm bản đồ ngả vàng cổ điển một chút cho hợp tông hoàng gia */
:deep(.leaflet-tile-pane) {
  filter: grayscale(15%) sepia(15%) hue-rotate(5deg);
}
/* ------------------------------- */

/* Phương thức thanh toán - Premium Cards */
.payment-check { display: none; }
.payment-option { 
    border: 1px solid rgba(181, 148, 67, 0.2); 
    transition: all 0.4s ease; cursor: pointer; background: #fff; 
}
.payment-option .icon-wrapper { color: #ccc; transition: 0.4s; }

.payment-option:hover { 
    border-color: rgba(212, 175, 55, 0.6); 
    background-color: #FAF9F5; 
    transform: translateX(5px);
}
.payment-option:hover .icon-wrapper { color: #B59443; }

.payment-check:checked + .payment-label .payment-option { 
    border-color: #D4AF37; 
    background-color: #FAF9F5; 
    box-shadow: 0 5px 20px rgba(212, 175, 55, 0.15); 
    border-left: 4px solid #D4AF37;
}
.payment-check:checked + .payment-label .payment-option .icon-wrapper { color: #D4AF37; }

/* Tóm tắt đơn hàng - VIP Certificate Card */
.summary-card-light {
  background: #ffffff;
  background-image: 
    linear-gradient(rgba(255,255,255,0.97), rgba(255,255,255,0.97)),
    url('https://www.transparenttextures.com/patterns/white-marble.png');
  position: relative;
  border: 1px solid #D4AF37; 
  border-radius: 2px;
  box-shadow: 0 15px 45px rgba(138, 106, 36, 0.15) !important; 
}
.summary-card-light::before {
    content: ''; position: absolute;
    top: 5px; left: 5px; right: 5px; bottom: 5px;
    border: 1px solid rgba(212, 175, 55, 0.4); 
    pointer-events: none; z-index: 1;
}
.card-inner-light { position: relative; z-index: 2; }

/* Ảnh sản phẩm trong VIP Card */
.img-container-light {
  width: 70px; height: 70px;
  border: 1px solid rgba(181, 148, 67, 0.2);
  display: flex; align-items: center; justify-content: center;
  border-radius: 2px;
}
.product-img { transition: transform 0.6s ease; }
.summary-card-light:hover .product-img { transform: scale(1.1); }

/* Nút Bấm VIP Royal Gold */
.btn-royal-gold {
  background: linear-gradient(135deg, #B59443 0%, #E5C762 50%, #B59443 100%);
  color: #1a1510 !important; font-weight: 800; 
  border: 1px solid rgba(255,255,255,0.4); border-radius: 2px;
  box-shadow: 0 4px 15px rgba(181, 148, 67, 0.4), inset 0 1px 0 rgba(255,255,255,0.5); 
  transition: all 0.4s ease; cursor: pointer;
}
.btn-royal-gold:hover:not(:disabled) {
  transform: translateY(-2px);
  background: linear-gradient(135deg, #D4AF37 0%, #F5DE88 50%, #D4AF37 100%);
  box-shadow: 0 8px 25px rgba(181, 148, 67, 0.6), inset 0 1px 0 rgba(255,255,255,0.8);
}
.btn-royal-gold:disabled { opacity: 0.6; filter: grayscale(40%); cursor: not-allowed; }

/* Phần Bảo Mật */
.royal-ornament { font-size: 28px; line-height: 1; filter: drop-shadow(0 2px 2px rgba(181, 148, 67, 0.3)); }
.security-text-royal { font-size: 11px; opacity: 0.9; }

/* Fix z-index Leaflet */
:deep(.leaflet-control-container) { z-index: 100; }
</style>