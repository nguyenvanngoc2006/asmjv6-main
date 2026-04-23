<template>
  <div class="login-container d-flex align-items-center justify-content-center animate__animated animate__fadeIn">
    
    <div class="login-wrapper bg-white shadow-lg rounded-4 animate__animated animate__fadeInUp">
      
      <div class="text-center mb-5">
        <div class="royal-logo-circle mx-auto mb-3 shadow-sm d-flex align-items-center justify-content-center">
          <i class="bi bi-crown-fill gold-text fs-2"></i>
        </div>
        <h2 class="luxury-title fw-bold text-dark letter-spacing-1 mb-1">GOLDEN <span class="gold-text-gradient">EMPIRE</span></h2>
        <p class="text-muted small mb-0 fw-bold letter-spacing-2 system-font mt-2" style="font-size: 10px;">CỔNG ĐĂNG NHẬP ĐẶC QUYỀN VIP</p>
      </div>

      <div v-if="errorMsg" class="alert custom-alert-danger mb-4 rounded-3 d-flex align-items-center shadow-sm animate__animated animate__shakeX system-font">
        <i class="bi bi-exclamation-triangle-fill me-3 fs-5"></i> 
        <span class="small fw-bold letter-spacing-1 text-uppercase">{{ errorMsg }}</span>
      </div>

      <button type="button" class="btn-google mb-4 rounded-pill shadow-sm system-font" @click="handleGoogleLogin">
        <img src="https://img.icons8.com/color/24/000000/google-logo.png" alt="Google" class="google-icon"/>
        <span class="fw-bold letter-spacing-1 small text-uppercase">Tiếp tục với Google</span>
      </button>

      <div class="divider d-flex align-items-center mb-4 opacity-75 system-font">
        <span class="line flex-grow-1 border-top border-gold-subtle"></span>
        <span class="text-muted px-3 fw-bold letter-spacing-1 text-uppercase" style="font-size: 10px;">Hoặc sử dụng Email</span>
        <span class="line flex-grow-1 border-top border-gold-subtle"></span>
      </div>

      <form @submit.prevent="handleLogin" class="system-font">
        
        <div class="mb-4 position-relative">
          <label class="r-label">Địa chỉ Email</label>
          <div class="input-group custom-input-group">
            <span class="input-group-text"><i class="bi bi-envelope"></i></span>
            <input type="email" v-model="form.email" class="form-control" placeholder="Tên đăng nhập..." required :disabled="isLoading">
          </div>
        </div>
        
        <div class="mb-4 position-relative">
          <label class="r-label">Mật khẩu bảo mật</label>
          <div class="input-group custom-input-group">
            <span class="input-group-text"><i class="bi bi-shield-lock"></i></span>
            <input :type="showPassword ? 'text' : 'password'" v-model="form.password" class="form-control pe-5" placeholder="Nhập mật khẩu..." required :disabled="isLoading">
            <i class="bi position-absolute top-50 end-0 translate-middle-y me-3 cursor-pointer text-muted fs-5 eye-icon" 
               :class="showPassword ? 'bi-eye-slash' : 'bi-eye'" 
               @click="showPassword = !showPassword" style="z-index: 10;"></i>
          </div>
        </div>

        <div class="d-flex justify-content-end mb-4">
          <router-link to="/forgot-password" class="forgot-link text-decoration-none small text-uppercase letter-spacing-1 fw-bold">Quên mật khẩu?</router-link>
        </div>

        <button class="btn-royal-gold w-100 text-uppercase letter-spacing-1 fw-bold mb-4 py-3 shadow rounded-pill" type="submit" :disabled="isLoading">
          <span v-if="isLoading" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
          {{ isLoading ? 'Đang xác thực...' : 'ĐĂNG NHẬP HỆ THỐNG' }}
        </button>
      </form>

      <div class="text-center pt-4 border-top border-gold-subtle system-font">
        <span class="text-muted text-uppercase letter-spacing-1 fw-medium" style="font-size: 11px;">Chưa sở hữu thẻ thành viên?</span><br>
        <router-link to="/register" class="register-link text-decoration-none fw-bold mt-2 d-inline-block text-uppercase letter-spacing-1">Đăng ký Đặc quyền VIP</router-link>
      </div>

    </div>
  </div>
</template>

<script setup lang="ts">
// GIỮ NGUYÊN 100% SCRIPT CỦA BẠN, KHÔNG SỬA ĐỔI BẤT KỲ LOGIC NÀO
import { reactive, ref } from 'vue';
import { useRouter } from 'vue-router';
import api from '@/api/index'; 

const router = useRouter();
const form = reactive({ email: '', password: '', remember: false });
const errorMsg = ref('');
const isLoading = ref(false);
const showPassword = ref(false);

const handleLogin = async () => {
  errorMsg.value = '';
  isLoading.value = true;

  try {
    const res = await api.post('/auth/login', {
      email: form.email,
      password: form.password
    });

    console.log("Đăng nhập thành công:", res.data);

    localStorage.setItem('token', res.data.token);
    
    const roleValue = res.data.role || (res.data.roles && res.data.roles[0]?.authority) || res.data.roles?.[0];
    localStorage.setItem('role', roleValue);
    
    localStorage.setItem('user', JSON.stringify(res.data.user || res.data));

    router.push('/').then(() => {
        window.location.reload();
    });

  } catch (error: any) {
    console.error("Lỗi đăng nhập:", error);
    if (error.response && error.response.status === 401) {
      errorMsg.value = "Sai email hoặc mật khẩu. Vui lòng thử lại!";
    } else {
      errorMsg.value = "Không thể kết nối đến máy chủ.";
    }
  } finally {
    isLoading.value = false;
  }
};

const handleGoogleLogin = () => {
  window.location.href = "http://localhost:8080/oauth2/authorization/google";
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   GIAO DIỆN BẠCH KIM & VÀNG (WHITE MARBLE & GOLD)
========================================== */
.login-container {
  min-height: 100vh;
  background-color: #fdfaf5; /* Nền kem sáng hoàng gia */
  background-image: url('https://www.transparenttextures.com/patterns/white-marble.png');
  padding: 2rem 1rem;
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

/* WRAPPER FORM */
.login-wrapper {
  width: 100%;
  max-width: 450px;
  padding: 4rem 3.5rem;
  border: 1px solid rgba(179, 135, 40, 0.15);
  position: relative;
  z-index: 10;
}

/* LOGO ICON */
.royal-logo-circle {
  width: 70px; height: 70px; border: 2px solid #D4AF37;
  border-radius: 50%; background: #fff;
}

/* ALERTS */
.custom-alert-danger { 
  background: #fff5f5; border: 1px solid #dc3545; 
  border-left: 4px solid #8b0000; color: #8b0000; 
}

/* NÚT GOOGLE */
.btn-google {
  display: flex; align-items: center; justify-content: center;
  width: 100%; padding: 12px; background: #fff;
  border: 1px solid #e0e0e0; color: #555; transition: all 0.3s ease; cursor: pointer;
}
.btn-google:hover { 
  border-color: #D4AF37; box-shadow: 0 5px 15px rgba(212, 175, 55, 0.1) !important; 
  color: #B38728; transform: translateY(-2px);
}
.google-icon { width: 20px; height: 20px; margin-right: 10px; }

/* LABEL & INPUTS */
.r-label { font-size: 11px; font-weight: 800; color: #888; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 8px; display: block; }
.custom-input-group { 
  background: #fcfcfc; border: 1px solid #e0e0e0; 
  border-radius: 12px; transition: all 0.3s; 
}
.custom-input-group .input-group-text { background-color: transparent; border: none; color: #B38728; padding-right: 5px; padding-left: 20px;}
.custom-input-group .form-control { border: none; background-color: transparent; box-shadow: none; padding: 14px 10px; font-size: 14px; color: #333; font-weight: 500;}
.custom-input-group:focus-within { 
  border-color: #D4AF37; background: #fff; 
  box-shadow: 0 0 0 0.25rem rgba(212, 175, 55, 0.15); 
}
.custom-input-group input:disabled { color: #888; cursor: not-allowed; }

/* ICON MẮT (PASSWORD) */
.eye-icon { transition: color 0.2s; }
.eye-icon:hover { color: #B38728 !important; }
.cursor-pointer { cursor: pointer; }

/* QUÊN MẬT KHẨU & ĐĂNG KÝ */
.forgot-link { color: #888; transition: color 0.3s; font-size: 11px;}
.forgot-link:hover { color: #B38728; text-decoration: none !important; }

.register-link { color: #111; transition: all 0.3s; position: relative; font-size: 13px;}
.register-link::after { content: ''; position: absolute; bottom: -4px; left: 0; width: 0; height: 2px; background: #D4AF37; transition: width 0.3s ease; }
.register-link:hover { color: #D4AF37; }
.register-link:hover::after { width: 100%; }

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

/* RESPONSIVE */
@media (max-width: 576px) {
  .login-wrapper { padding: 3rem 2rem; border: none; box-shadow: 0 10px 30px rgba(0,0,0,0.08) !important; }
}
</style>