<template>
  <div class="luxury-profile-page min-vh-100 py-5 animate__animated animate__fadeIn">
    <div class="container">
      <div class="row g-5">
        
        <div class="col-lg-3">
          <div class="account-sidebar shadow-lg rounded-4">
            
            <div class="user-info-header bg-fdf border-bottom border-gold-subtle">
              <div class="avatar-wrapper mb-3 shadow-sm bg-white">
                <img :src="`https://ui-avatars.com/api/?name=${user.fullName || 'User'}&background=D4AF37&color=fff&size=128&bold=true`" class="user-avatar" alt="Avatar">
              </div>
              <h5 class="user-name luxury-title text-dark">{{ user.fullName || 'Khách hàng VIP' }}</h5>
              <div class="user-role-badge mt-2 shadow-sm">
                <i class="bi bi-award-fill gold-text me-1"></i>
                <span>{{ user.role === 'ROLE_ADMIN' || user.role === 'ADMIN' ? 'Quản Trị Viên' : 'Thành viên VIP' }}</span>
              </div>
            </div>
            
            <div class="account-nav mt-3 bg-white system-font pb-3">
              <router-link to="/profile" class="nav-link-custom" active-class="active">
                <div class="nav-icon"><i class="bi bi-person-vcard"></i></div> Hồ sơ cá nhân
              </router-link>
              <router-link to="/orders" class="nav-link-custom" active-class="active">
                <div class="nav-icon"><i class="bi bi-clock-history"></i></div> Lịch sử giao dịch
              </router-link>
              <router-link to="/change-password" class="nav-link-custom" active-class="active">
                <div class="nav-icon"><i class="bi bi-shield-lock-fill"></i></div> Đổi mật khẩu
              </router-link>
              <div class="px-4 my-3"><hr class="border-gold-subtle m-0"></div>
              <button @click="handleLogout" class="nav-link-custom w-100 border-0 bg-transparent text-start text-danger hover-danger">
                <div class="nav-icon"><i class="bi bi-box-arrow-right"></i></div> Đăng xuất
              </button>
            </div>
            
          </div>
        </div>

        <div class="col-lg-9">
          <div class="profile-card shadow-lg rounded-4 h-100 bg-white animate__animated animate__fadeInUp">
            
            <div class="d-flex justify-content-between align-items-center border-bottom border-gold-subtle pb-4 mb-4">
              <div class="d-flex align-items-center">
                <div class="icon-circle bg-fdf me-3 shadow-sm"><i class="bi bi-shield-check gold-text fs-4"></i></div>
                <div>
                  <h3 class="section-title luxury-title text-uppercase letter-spacing-1 mb-1 text-dark">Bảo mật tài khoản</h3>
                  <span class="section-subtitle text-muted letter-spacing-1 small system-font fw-medium">Bảo vệ quyền lợi và tài sản số của thượng khách</span>
                </div>
              </div>
            </div>

            <div v-if="successMsg" class="alert custom-alert-success rounded-3 mb-4 d-flex align-items-center shadow-sm system-font animate__animated animate__fadeInDown">
              <i class="bi bi-check-circle-fill fs-5 me-3"></i> 
              <span class="fw-bold letter-spacing-1 small text-uppercase">{{ successMsg }}</span>
            </div>
            <div v-if="errorMsg" class="alert custom-alert-danger rounded-3 mb-4 d-flex align-items-center shadow-sm system-font animate__animated animate__shakeX">
              <i class="bi bi-exclamation-triangle-fill fs-5 me-3"></i> 
              <span class="fw-bold letter-spacing-1 small text-uppercase">{{ errorMsg }}</span>
            </div>

            <form @submit.prevent="updatePassword" class="px-md-2 mt-4 system-font">
              <div class="row g-0 rounded-4 overflow-hidden border border-gold-subtle shadow-sm">
                
                <div class="col-md-8 p-4 p-md-5 bg-white">
                  
                  <div class="mb-4">
                    <label class="r-label">Mật khẩu hiện tại</label>
                    <input type="password" v-model="pwd.current" class="r-input w-100" placeholder="Nhập mật khẩu đang sử dụng..." required :disabled="isLoading">
                  </div>
                  
                  <div class="mb-4">
                    <label class="r-label">Mật khẩu bảo mật mới</label>
                    <input type="password" v-model="pwd.new" class="r-input w-100" placeholder="Tối thiểu 6 ký tự..." required minlength="6" :disabled="isLoading">
                    <div class="form-text small text-muted mt-2 fw-medium letter-spacing-1" style="font-size: 11px;">
                      <i class="bi bi-info-circle gold-text me-1"></i> Khuyến nghị sử dụng mật khẩu mạnh bao gồm chữ và số.
                    </div>
                  </div>
                  
                  <div class="mb-4">
                    <label class="r-label">Xác nhận mật khẩu mới</label>
                    <input type="password" v-model="pwd.confirm" class="r-input w-100" placeholder="Nhập lại mật khẩu mới..." required :disabled="isLoading">
                  </div>
                  
                  <div class="mt-5 pt-4 border-top border-gold-subtle d-flex align-items-center justify-content-end">
                    <button type="submit" class="btn-royal-gold text-uppercase letter-spacing-1 fw-bold px-5 py-3 rounded-pill shadow" :disabled="isLoading">
                      <span v-if="isLoading" class="spinner-border spinner-border-sm me-2"></span>
                      <i v-else class="bi bi-key-fill me-2"></i> Xác nhận thay đổi
                    </button>
                  </div>
                  
                </div>

                <div class="col-md-4 d-none d-md-flex flex-column align-items-center justify-content-center bg-marble-light border-start border-gold-subtle text-center p-4 p-lg-5 relative">
                  <div class="shield-bg"><i class="bi bi-shield-fill text-white"></i></div>
                  <i class="bi bi-safe2 gold-text display-3 mb-4 z-1 shadow-icon"></i>
                  <h6 class="luxury-title fw-bold text-uppercase letter-spacing-1 text-dark mb-3 z-1">Trung tâm bảo mật</h6>
                  <p class="text-muted small fw-medium z-1" style="line-height: 1.8;">Golden Empire áp dụng giao thức mã hóa RSA 2048-bit tiên tiến nhất để bảo vệ tuyệt đối thông tin định danh của quý khách.</p>
                </div>
                
              </div>
            </form>
            
          </div>
        </div>
        
      </div>
    </div>
  </div>
</template>

<script setup>
// GIỮ NGUYÊN 100% SCRIPT CỦA BẠN, KHÔNG SỬA ĐỔI BẤT KỲ LOGIC NÀO
import { reactive, ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import api from '@/api/index';

const router = useRouter();
const pwd = reactive({ current: '', new: '', confirm: '' });
const successMsg = ref('');
const errorMsg = ref('');
const isLoading = ref(false);

const user = reactive({
  fullName: '',
  role: ''
});

const getUserEmail = () => {
  try {
    let email = localStorage.getItem('user') || localStorage.getItem('email');
    if (email) return email.replace(/"/g, ''); 
  } catch (e) { return ''; }
  return '';
};

const fetchUserInfo = async () => {
  const emailParam = getUserEmail();
  if (!emailParam) return;

  try {
    const res = await api.get(`/profile?email=${encodeURIComponent(emailParam)}`);
    user.fullName = res.data.fullName || '';
    user.role = res.data.role || 'ROLE_USER';
  } catch (error) {
    console.error("Lỗi lấy thông tin user:", error);
  }
};

const updatePassword = async () => {
  errorMsg.value = '';
  successMsg.value = '';
  
  if (pwd.new !== pwd.confirm) {
    errorMsg.value = 'Mật khẩu xác nhận không trùng khớp!';
    return;
  }
  
  if (pwd.new.length < 6) {
    errorMsg.value = 'Mật khẩu mới phải có ít nhất 6 ký tự!';
    return;
  }

  const emailParam = getUserEmail();
  if (!emailParam) {
    errorMsg.value = 'Hết phiên đăng nhập. Vui lòng đăng nhập lại!';
    return;
  }

  isLoading.value = true;

  try {
    const payload = {
      currentPassword: pwd.current,
      newPassword: pwd.new
    };

    await api.post(`/profile/change-password?email=${encodeURIComponent(emailParam)}`, payload);
    
    successMsg.value = 'Đổi mật khẩu thành công! Quý khách có thể sử dụng mật khẩu mới.';
    pwd.current = ''; 
    pwd.new = ''; 
    pwd.confirm = '';
    
  } catch (error) {
    console.error("Lỗi khi đổi mật khẩu:", error);
    if (error.response && error.response.data && error.response.data.error) {
      errorMsg.value = error.response.data.error;
    } else {
      errorMsg.value = "Lỗi hệ thống. Vui lòng thử lại sau!";
    }
  } finally {
    isLoading.value = false;
  }
};

const handleLogout = () => { 
  if(confirm('Quý khách có chắc chắn muốn đăng xuất khỏi hệ thống?')) {
    localStorage.removeItem('user');
    localStorage.removeItem('email');
    localStorage.removeItem('token');
    router.push('/login'); 
  }
};

onMounted(() => {
  fetchUserInfo();
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   GIAO DIỆN BẠCH KIM & VÀNG (WHITE MARBLE & GOLD)
========================================== */
.luxury-profile-page {
  background-color: #fdfaf5 !important; /* Nền kem sáng hoàng gia */
  background-image: url('https://www.transparenttextures.com/patterns/white-marble.png');
}

/* ĐỒNG BỘ FONT CHỮ */
.luxury-title { font-family: 'Cinzel', serif; }
.system-font { font-family: 'Montserrat', sans-serif; }

.gold-text-gradient {
  background: linear-gradient(135deg, #B38728 0%, #D4AF37 50%, #AA771C 100%);
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.gold-text { color: #B38728 !important; }
.border-gold-subtle { border-color: rgba(179, 135, 40, 0.2) !important; }
.letter-spacing-1 { letter-spacing: 1px; }
.letter-spacing-2 { letter-spacing: 2px; }

/* Các Nền & Icon */
.bg-fdf { background: #fdfbf7; }
.bg-marble-light { background: #fcfcfc url('https://www.transparenttextures.com/patterns/white-marble.png'); }
.icon-circle { width: 50px; height: 50px; border-radius: 50%; display: flex; justify-content: center; align-items: center; border: 1px solid #eee;}

/* ALERTS */
.custom-alert-danger { 
  background: #fff5f5; border: 1px solid #dc3545; 
  border-left: 4px solid #8b0000; color: #8b0000; 
}
.custom-alert-success { 
  background: #fdfbf7; border: 1px solid #D4AF37; 
  border-left: 4px solid #D4AF37; color: #B38728; 
}

/* SIDEBAR TÀI KHOẢN */
.account-sidebar { 
  background: #ffffff; border: 1px solid rgba(179, 135, 40, 0.15);
  overflow: hidden; position: sticky; top: 100px; 
}
.user-info-header { padding: 40px 20px 30px; text-align: center; }
.avatar-wrapper { 
  width: 100px; height: 100px; margin: 0 auto; 
  border-radius: 50%; padding: 4px; border: 1px solid #D4AF37; 
}
.user-avatar { width: 100%; height: 100%; border-radius: 50%; object-fit: cover; }
.user-name { font-weight: 800; font-size: 1.3rem; margin-bottom: 5px; }
.user-role-badge { 
  display: inline-block; background: #fff; color: #111; 
  font-size: 10px; text-transform: uppercase; letter-spacing: 1px; 
  padding: 5px 12px; border-radius: 50px; border: 1px solid #e8dcc4; font-weight: bold;
}

/* NAV MENU SIDEBAR */
.account-nav { padding-bottom: 20px; }
.nav-link-custom { 
  display: flex; align-items: center; padding: 16px 25px; 
  color: #666; text-decoration: none; transition: all 0.3s; 
  font-weight: 600; font-size: 13px; text-transform: uppercase; letter-spacing: 1px;
  border-left: 3px solid transparent; background: #fff;
}
.nav-icon {
  width: 35px; height: 35px; border-radius: 8px; background: #f9f9f9;
  display: flex; align-items: center; justify-content: center;
  margin-right: 15px; color: #888; transition: 0.3s; border: 1px solid #eee;
}
.nav-link-custom:hover { background-color: #fdfbf7; color: #B38728; }
.nav-link-custom:hover .nav-icon { background: #fff; color: #B38728; border-color: #D4AF37; }

.nav-link-custom.active { 
  color: #111; background-color: #fdfbf7; border-left-color: #D4AF37; font-weight: 800; 
}
.nav-link-custom.active .nav-icon { background: #fff; color: #D4AF37; border-color: #D4AF37; box-shadow: 0 2px 5px rgba(212, 175, 55, 0.2);}

.hover-danger { transition: 0.3s; }
.hover-danger:hover { color: #dc3545 !important; background-color: #fff5f5 !important; }
.hover-danger:hover .nav-icon { color: #dc3545 !important; border-color: #dc3545 !important; background: #fff; }

/* PROFILE CARD MỚI */
.profile-card { 
  border: 1px solid rgba(179, 135, 40, 0.15); padding: 40px; 
}
@media (max-width: 768px) { .profile-card { padding: 25px; } }

/* FORM INPUTS */
.r-label { font-size: 11px; font-weight: 800; color: #888; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 8px; display: block; }
.r-input {
  background: #fcfcfc; border: 1px solid #e0e0e0; padding: 14px 15px;
  border-radius: 8px; font-size: 14px; transition: 0.3s; font-weight: 500; color: #333;
}
.r-input:focus { border-color: #D4AF37; background: #fff; outline: none; box-shadow: 0 0 0 0.25rem rgba(212, 175, 55, 0.15); }
.r-input:disabled { background: #f0f0f0; color: #888; border-color: #eee; cursor: not-allowed; }

/* NÚT SUBMIT GOLD */
.btn-royal-gold {
  background: linear-gradient(135deg, #D4AF37 0%, #AA771C 100%);
  color: #fff !important; border: none; transition: all 0.4s;
  font-size: 14px;
}
.btn-royal-gold:hover:not(:disabled) {
  transform: translateY(-2px); box-shadow: 0 8px 20px rgba(179, 135, 40, 0.3) !important;
}
.btn-royal-gold:disabled { background: #e0e0e0; color: #888 !important; cursor: not-allowed; box-shadow: none !important; transform: none;}

/* INFO SIDEBAR TRUNG TÂM BẢO MẬT */
.relative { position: relative; }
.z-1 { z-index: 1; }
.shield-bg {
  position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
  font-size: 18rem; color: #fff; opacity: 0.5; z-index: 0; pointer-events: none;
}
.shadow-icon { filter: drop-shadow(0 5px 10px rgba(212, 175, 55, 0.4)); }
</style>