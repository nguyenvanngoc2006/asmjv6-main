<template>
  <div class="admin-chat-page p-4 p-md-5 d-flex flex-column animate__animated animate__fadeIn" style="height: calc(100vh - 0px);">
    
    <div class="d-flex justify-content-between align-items-center mb-4 flex-wrap gap-4 border-bottom-gold pb-3 flex-shrink-0">
      <div class="d-flex align-items-center">
        <div class="royal-logo-circle me-3 shadow-sm d-flex align-items-center justify-content-center">
          <i class="bi bi-headset gold-text fs-4"></i>
        </div>
        <div>
          <h2 class="luxury-title mb-0">TƯ VẤN <span class="gold-text-gradient">THƯỢNG KHÁCH</span></h2>
          <p class="text-muted small mb-0 fw-bold letter-spacing-2 system-font mt-1" style="font-size: 11px;">TRUNG TÂM CHĂM SÓC KHÁCH HÀNG VIP</p>
        </div>
      </div>
      <span class="status-pill bg-success-light system-font shadow-sm border">
        <i class="bi bi-circle-fill me-2 text-success" style="font-size: 8px;"></i> Đang trực tuyến
      </span>
    </div>

    <div class="row g-0 flex-grow-1 bg-white rounded-4 shadow-sm border border-gold-subtle overflow-hidden system-font mb-3">
      
      <div class="col-md-4 col-lg-3 border-end border-gold-subtle d-flex flex-column h-100 bg-fdf">
        <div class="p-4 border-bottom border-gold-subtle bg-white">
          <div class="position-relative search-royal-wrapper w-100">
            <i class="bi bi-search position-absolute top-50 start-0 translate-middle-y ms-3 gold-text"></i>
            <input type="text" class="form-control search-royal rounded-pill ps-5 w-100" placeholder="Tìm kiếm kết nối...">
          </div>
        </div>
        
        <div class="flex-grow-1 overflow-auto custom-scrollbar session-list">
          <div class="list-group list-group-flush">
            
            <a href="javascript:void(0)" v-for="s in sessions" :key="s.id" @click.prevent="loadChat(s)" 
               class="list-group-item list-group-item-action p-3 border-0 border-bottom border-gold-subtle session-item" 
               :class="{ 'session-active': activeSession?.id === s.id }">
              <div class="d-flex align-items-center">
                <div class="position-relative avatar-royal border p-1 bg-white flex-shrink-0">
                  <img :src="`https://ui-avatars.com/api/?name=${s.userName}&background=D4AF37&color=fff&bold=true`" class="w-100 h-100 rounded-circle object-fit-cover" alt="Avatar">
                  <span class="position-absolute bottom-0 end-0 p-1 bg-success border border-2 border-white rounded-circle" style="transform: translate(10%, 10%);"></span>
                </div>
                <div class="ms-3 overflow-hidden w-100">
                  <div class="d-flex justify-content-between align-items-center mb-1">
                    <h6 class="mb-0 fw-bold text-truncate text-dark luxury-font" style="max-width: 65%; font-size: 14px;">{{ s.userName }}</h6>
                    <small class="text-muted fw-bold" style="font-size: 10px;">{{ s.time }}</small>
                  </div>
                  <small class="text-muted text-truncate d-block fw-medium" style="font-size: 12px;">{{ s.lastMessage || 'Nhấn để xem tin nhắn...' }}</small>
                </div>
              </div>
            </a>
            
            <div v-if="sessions.length === 0" class="text-center p-5 text-muted d-flex flex-column align-items-center">
              <div class="icon-circle bg-white shadow-sm mb-3" style="width: 60px; height: 60px;"><i class="bi bi-inbox fs-3 gold-text"></i></div>
              <span class="fw-bold small text-uppercase letter-spacing-1">Chưa có kết nối</span>
            </div>

          </div>
        </div>
      </div>

      <div class="col-md-8 col-lg-9 d-flex flex-column h-100 position-relative bg-marble-light" v-if="activeSession">
        
        <div class="p-3 px-4 bg-white border-bottom border-gold-subtle shadow-sm flex-shrink-0 d-flex align-items-center z-1">
          <div class="avatar-royal border p-1 bg-light me-3 flex-shrink-0" style="width: 48px; height: 48px;">
            <img :src="`https://ui-avatars.com/api/?name=${activeSession.userName}&background=D4AF37&color=fff&bold=true`" class="w-100 h-100 rounded-circle object-fit-cover">
          </div>
          <div>
            <h6 class="mb-1 fw-bold text-dark luxury-font fs-5">{{ activeSession.userName }}</h6>
            <small class="text-success fw-bold text-uppercase letter-spacing-1" style="font-size: 10px;">
              <i class="bi bi-circle-fill me-1" style="font-size: 6px; vertical-align: middle;"></i> Đang kết nối
            </small>
          </div>
          <div class="ms-auto">
            <button class="btn btn-light rounded-circle shadow-sm text-muted btn-icon-hover border"><i class="bi bi-three-dots-vertical"></i></button>
          </div>
        </div>
        
        <div id="chatBody" class="flex-grow-1 p-4 overflow-auto d-flex flex-column custom-scrollbar">
          <div v-for="msg in messages" :key="msg.id" class="d-flex mb-4 animate__animated animate__fadeInUp animate__faster" :class="msg.isAdmin ? 'justify-content-end' : 'justify-content-start'">
            
            <img v-if="!msg.isAdmin" :src="`https://ui-avatars.com/api/?name=${activeSession.userName}&background=f0f0f0&color=333&bold=true`" class="rounded-circle shadow-sm me-2 align-self-end mb-4" style="width: 28px; height: 28px;">

            <div class="d-flex flex-column" :class="msg.isAdmin ? 'align-items-end ms-5' : 'align-items-start me-5'" style="max-width: 65%;">
              
              <div v-if="msg.content" class="px-4 py-2 shadow-sm chat-bubble" 
                   :class="msg.isAdmin ? 'bubble-admin' : 'bubble-user'">
                {{ msg.content }}
              </div>
              
              <img v-if="msg.imageUrl" :src="`http://localhost:8080/images/${msg.imageUrl}`" 
                   class="mt-2 rounded-3 shadow-sm border bg-white p-1" style="max-height: 250px; max-width: 100%; cursor: zoom-in;" 
                   @click="openImage(`http://localhost:8080/images/${msg.imageUrl}`)">

              <a v-if="msg.product" :href="`/product/${msg.product.id}`" target="_blank" class="text-decoration-none mt-2 product-chat-card d-block w-100">
                <div class="bg-white border rounded-3 p-2 shadow-sm d-flex align-items-center card-hover-effect">
                  <div class="border p-1 bg-fdf me-3 rounded-2" style="width: 70px; height: 70px;">
                    <img :src="`http://localhost:8080/images/${msg.product.imageUrl}`" class="w-100 h-100 object-fit-contain mix-blend-multiply" @error="handleImageError">
                  </div>
                  <div class="overflow-hidden text-start pe-2">
                    <small class="fw-bold d-block text-dark text-truncate system-font mb-1">{{ msg.product.name }}</small>
                    <span class="gold-text fw-bold small letter-spacing-1">{{ formatPrice(msg.product.price) }}</span>
                    <div class="mt-1"><span class="badge bg-dark" style="font-size: 8px;">XEM CHI TIẾT</span></div>
                  </div>
                </div>
              </a>

              <small class="text-muted mt-1 fw-bold" style="font-size: 10px;">{{ formatTime(msg.createdAt) }} <span v-if="msg.isAdmin" class="ms-1 text-primary"><i class="bi bi-check2-all"></i></span></small>
            </div>
          </div>
        </div>

        <div class="p-3 px-4 bg-white border-top border-gold-subtle flex-shrink-0 z-1">
          
          <div v-if="imagePreviewUrl" class="mb-3 position-relative border p-1 bg-light shadow-sm rounded-3 d-inline-block animate__animated animate__zoomIn">
            <img :src="imagePreviewUrl" class="rounded-2" style="max-height: 80px; object-fit: cover;">
            <button @click="cancelImage" class="btn btn-sm btn-danger rounded-circle position-absolute top-0 start-100 translate-middle shadow" style="width: 24px; height: 24px; padding: 0; line-height: 1;"><i class="bi bi-x"></i></button>
          </div>

          <div class="input-group shadow-sm border bg-fdf p-2 align-items-center rounded-pill">
            <label class="btn btn-light rounded-circle text-muted border-0 me-1 btn-icon-hover shadow-sm" title="Đính kèm hình ảnh" style="width: 40px; height: 40px; padding: 0; display: flex; align-items: center; justify-content: center;">
              <i class="bi bi-image fs-5"></i>
              <input type="file" ref="fileInput" @change="handleImageSelect" hidden accept="image/*">
            </label>
            <button class="btn btn-light rounded-circle text-muted border-0 me-2 btn-icon-hover shadow-sm" @click="showProductModal = true" title="Gửi thẻ sản phẩm" style="width: 40px; height: 40px; padding: 0; display: flex; align-items: center; justify-content: center;">
              <i class="bi bi-bag-heart fs-5"></i>
            </button>
            
            <input type="text" v-model="newMessage" class="form-control bg-transparent border-0 shadow-none px-3 fw-medium" placeholder="Nhập tin nhắn hỗ trợ..." @keypress.enter="sendMessage">
            
            <button class="btn btn-royal-gold rounded-pill px-4 py-2 fw-bold text-uppercase letter-spacing-1 ms-2 shadow-sm" @click="sendMessage">
              <i class="bi bi-send-fill me-2"></i> Gửi
            </button>
          </div>
        </div>
      </div>
      
      <div v-else class="col-md-8 col-lg-9 d-flex flex-column align-items-center justify-content-center h-100 bg-marble-light">
        <div class="icon-circle bg-white shadow-lg mb-4" style="width: 100px; height: 100px;">
          <i class="bi bi-chat-heart-fill gold-text fs-1"></i>
        </div>
        <h4 class="fw-bold text-dark luxury-title text-uppercase letter-spacing-1 mb-2">Trung tâm sẵn sàng</h4>
        <p class="small text-muted letter-spacing-1 system-font fw-medium">Chọn một khách hàng bên trái để bắt đầu phiên tư vấn chuyên nghiệp.</p>
      </div>
    </div>

    <div v-if="showProductModal" class="modal fade show d-block" style="background: rgba(0,0,0,0.5); z-index: 1060; backdrop-filter: blur(4px);">
      <div class="modal-dialog modal-xl modal-dialog-scrollable modal-dialog-centered">
        <div class="modal-content royal-modal-white border-0 shadow-lg">
          <div class="modal-header border-bottom-gold bg-fdf px-4 py-3">
            <h5 class="modal-title luxury-title fw-bold text-uppercase letter-spacing-1 text-dark">
              <i class="bi bi-gem gold-text me-2"></i>Chọn Tuyệt tác Tư vấn
            </h5>
            <button type="button" class="btn-close shadow-none" @click="showProductModal = false"></button>
          </div>
          <div class="modal-body bg-white p-4 p-md-5 system-font custom-scrollbar">
            <div class="row g-4">
              <div class="col-md-4 col-lg-3" v-for="p in products" :key="p.id">
                <div class="card h-100 cursor-pointer shadow-sm border-0 bg-fdf product-card-hover" @click="sendProduct(p)">
                  <div class="card-body p-3 text-center d-flex flex-column align-items-center">
                    <div class="border p-2 bg-white mb-3 w-100 rounded-3 d-flex justify-content-center align-items-center" style="height: 150px;">
                      <img :src="`http://localhost:8080/images/${p.imageUrl}`" class="img-fluid mix-blend-multiply" style="max-height: 100%; object-fit: contain;" @error="handleImageError">
                    </div>
                    <h6 class="fw-bold text-dark mb-2 system-font" style="font-size: 13px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.4;">{{ p.name }}</h6>
                    <span class="gold-text fw-bold small letter-spacing-1 mt-auto">{{ formatPrice(p.price) }}</span>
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
// GIỮ NGUYÊN 100% SCRIPT CỦA BẠN, KHÔNG SỬA ĐỔI BẤT KỲ LOGIC NÀO
import { ref, onMounted, onUnmounted, nextTick } from 'vue';
import api from '@/api/index';

const sessions = ref<any[]>([]);
const activeSession = ref<any>(null);
const messages = ref<any[]>([]);
const newMessage = ref('');
const showProductModal = ref(false);
const products = ref<any[]>([]);
let pollingTimer: any = null;

const fileInput = ref<any>(null);
const imageFile = ref<File | null>(null);
const imagePreviewUrl = ref('');

const fetchSessions = async () => {
  try {
    const res = await api.get('/admin/chat/sessions');
    sessions.value = res.data;
  } catch (e) { console.error("Lỗi fetch sessions", e); }
};

const fetchProducts = async () => {
  try {
    const res = await api.get('/admin/products');
    products.value = res.data;
  } catch (e) { console.error("Lỗi fetch products", e); }
};

const loadChat = async (session: any) => {
  activeSession.value = session;
  await refreshMessages();
  scrollToBottom();
  
  if (pollingTimer) clearInterval(pollingTimer);
  pollingTimer = setInterval(refreshMessages, 4000);
};

const refreshMessages = async () => {
  if (!activeSession.value) return;
  try {
    const res = await api.get(`/admin/chat/messages/${activeSession.value.id}`);
    messages.value = res.data;
  } catch (e) { console.error("Lỗi refresh messages", e); }
};

const handleImageSelect = (e: any) => {
  const file = e.target.files[0];
  if (file) {
    imageFile.value = file;
    imagePreviewUrl.value = URL.createObjectURL(file);
  }
};

const cancelImage = () => {
  imageFile.value = null;
  imagePreviewUrl.value = '';
  if (fileInput.value) fileInput.value.value = '';
};

const sendMessage = async () => {
  if (!activeSession.value) return alert("Vui lòng chọn khách hàng cần tư vấn trước!");
  if (!newMessage.value.trim() && !imageFile.value) return;

  let sent = false;

  if (imageFile.value) {
    const formData = new FormData();
    formData.append('sessionId', activeSession.value.id.toString());
    formData.append('file', imageFile.value);
    try {
      await api.post('/admin/chat/upload', formData, { headers: { 'Content-Type': 'multipart/form-data' } });
      cancelImage();
      sent = true;
    } catch (e) { alert("Lỗi gửi ảnh!"); }
  }

  if (newMessage.value.trim()) {
    const params = new URLSearchParams();
    params.append('sessionId', activeSession.value.id.toString());
    params.append('content', newMessage.value.trim());
    try {
      await api.post('/admin/chat/send', params, {
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
      });
      newMessage.value = '';
      sent = true;
    } catch (e) { alert("Lỗi gửi tin nhắn!"); }
  }

  if (sent) {
    await refreshMessages();
    scrollToBottom();
    fetchSessions(); 
  }
};

const sendProduct = async (product: any) => {
  if (!activeSession.value) return;
  
  const params = new URLSearchParams();
  params.append('sessionId', activeSession.value.id.toString());
  params.append('content', 'Gợi ý tuyệt tác từ chuyên viên:');
  params.append('productId', product.id.toString()); 

  try {
    await api.post('/admin/chat/send', params, {
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
    });
    
    showProductModal.value = false;
    await refreshMessages();
    scrollToBottom();
    fetchSessions();
  } catch (e) { 
    console.error("Lỗi 400:", e);
    alert("Lỗi gửi thẻ sản phẩm! Vui lòng kiểm tra lại kết nối."); 
  }
};

const handleImageError = (e: any) => {
  e.target.src = 'https://via.placeholder.com/150';
};

const formatPrice = (val: number) => new Intl.NumberFormat('vi-VN').format(val) + ' ₫';
const formatTime = (dateString: string) => {
  if (!dateString) return '';
  const d = new Date(dateString);
  return `${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`;
};

const scrollToBottom = async () => {
  await nextTick();
  const chatBody = document.getElementById('chatBody');
  if (chatBody) chatBody.scrollTop = chatBody.scrollHeight;
};

const openImage = (url: string) => window.open(url, '_blank');

onMounted(() => {
  fetchSessions();
  fetchProducts();
});

onUnmounted(() => {
  if (pollingTimer) clearInterval(pollingTimer);
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   BẠCH KIM SANG TRỌNG (WHITE MARBLE & GOLD)
========================================== */
.admin-chat-page {
  background-color: #fdfaf5; /* Nền kem nhạt quý tộc */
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
.letter-spacing-1 { letter-spacing: 1px; }
.letter-spacing-2 { letter-spacing: 2px; }

/* Các nền tảng */
.bg-fdf { background: #fdfbf7; }
.bg-marble-light { background: #fcfcfc url('https://www.transparenttextures.com/patterns/white-marble.png'); }

/* HEADER ICON & STATUS */
.royal-logo-circle {
  width: 45px; height: 45px; border: 2px solid #D4AF37;
  border-radius: 50%; background: #fff;
}
.status-pill { 
  font-size: 11px; font-weight: 700; padding: 8px 16px; border-radius: 50px; 
  display: inline-flex; align-items: center; justify-content: center;
  white-space: nowrap; letter-spacing: 0.5px; text-transform: uppercase;
}
.bg-success-light { background: #e6f7ed; color: #1e7e34; border-color: #c3e6cb;}

/* TÌM KIẾM TRONG SIDEBAR */
.search-royal-wrapper { width: 100%; }
.search-royal {
  background: #fff; border: 1px solid #e0e0e0; padding: 10px 20px;
  font-size: 13px; transition: 0.3s; box-shadow: 0 2px 5px rgba(0,0,0,0.02);
}
.search-royal:focus { border-color: #D4AF37; outline: none; box-shadow: 0 0 10px rgba(212, 175, 55, 0.15); }

/* DANH SÁCH SESSION */
.avatar-royal { width: 45px; height: 45px; border-radius: 50%; }
.session-item { transition: all 0.3s ease; border-left: 4px solid transparent !important; background: transparent; }
.session-item:hover { background-color: #fff; border-left-color: #e8dcc4 !important; }
.session-active { background-color: #fff !important; border-left-color: #D4AF37 !important; box-shadow: 0 4px 10px rgba(0,0,0,0.02);}

/* CHAT BUBBLES - HIỆN ĐẠI BO TRÒN */
.chat-bubble { font-size: 14px; line-height: 1.5; font-weight: 500; }
.bubble-admin { 
  background: #111; color: #fff; 
  border-radius: 16px 16px 0 16px; /* Bo tròn kiểu iMessage (Góc nhọn hướng về người gửi) */
  border: 1px solid #333;
}
.bubble-user { 
  background: #fff; color: #333; 
  border: 1px solid #eaeaea; 
  border-radius: 16px 16px 16px 0;
}

/* KHUNG INPUT */
.btn-icon-hover { transition: 0.3s; background: #fff;}
.btn-icon-hover:hover { background: #D4AF37 !important; color: #fff !important; }
.btn-royal-gold {
  background: linear-gradient(135deg, #D4AF37 0%, #AA771C 100%);
  color: #fff !important; border: none; font-weight: 700; transition: all 0.4s;
  font-size: 13px;
}
.btn-royal-gold:hover:not(:disabled) {
  transform: translateY(-2px); box-shadow: 0 6px 15px rgba(179, 135, 40, 0.4) !important;
}

/* THẺ SẢN PHẨM TRONG CHAT */
.card-hover-effect { transition: 0.3s; }
.product-chat-card:hover .card-hover-effect { border-color: #D4AF37 !important; box-shadow: 0 5px 15px rgba(212, 175, 55, 0.15) !important; transform: translateY(-2px);}

/* MODAL CHỌN SẢN PHẨM */
.royal-modal-white { border-radius: 16px; overflow: hidden; border: none; }
.product-card-hover { transition: all 0.3s ease; border-radius: 12px; border: 1px solid #eaeaea !important;}
.product-card-hover:hover { transform: translateY(-5px); box-shadow: 0 10px 25px rgba(179, 135, 40, 0.1) !important; border-color: #D4AF37 !important; }

/* TIỆN ÍCH CHUNG */
.icon-circle { border-radius: 50%; display: flex; justify-content: center; align-items: center; border: 1px solid #eee;}
.cursor-pointer { cursor: pointer; }
.mix-blend-multiply { mix-blend-mode: multiply; }

/* SCROLLBAR MƯỢT */
.custom-scrollbar::-webkit-scrollbar { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: #d1d1d1; border-radius: 10px; }
.custom-scrollbar::-webkit-scrollbar-thumb:hover { background: #D4AF37; }
</style>