<template>
  <div class="forgot-password-container d-flex align-items-center justify-content-center animate__animated animate__fadeIn">
    
    <div class="forgot-wrapper bg-white shadow-lg rounded-4 animate__animated animate__fadeInUp">
      
      <div class="text-center mb-5">
        <div class="royal-logo-circle mx-auto mb-3 shadow-sm d-flex align-items-center justify-content-center">
          <i class="bi bi-shield-lock-fill gold-text fs-2"></i>
        </div>
        <h2 class="luxury-title fw-bold text-dark letter-spacing-1 mb-1">KHÔI PHỤC <span class="gold-text-gradient">ĐẶC QUYỀN</span></h2>
        <p class="text-muted small mb-0 fw-medium letter-spacing-1 system-font mt-2" style="font-size: 11px;">
          {{ step === 1 ? 'VUI LÒNG CUNG CẤP EMAIL ĐỂ NHẬN MÃ XÁC THỰC' : 'XÁC THỰC OTP VÀ THIẾT LẬP MẬT KHẨU MỚI' }}
        </p>
      </div>

      <div v-if="errorMsg" class="alert custom-alert-danger mb-4 rounded-3 d-flex align-items-center shadow-sm animate__animated animate__shakeX system-font">
        <i class="bi bi-exclamation-triangle-fill me-3 fs-5"></i> 
        <span class="small fw-bold letter-spacing-1 text-uppercase">{{ errorMsg }}</span>
      </div>
      <div v-if="successMsg" class="alert custom-alert-success mb-4 rounded-3 d-flex align-items-center shadow-sm animate__animated animate__fadeInDown system-font">
        <i class="bi bi-check-circle-fill me-3 fs-5"></i> 
        <span class="small fw-bold letter-spacing-1 text-uppercase">{{ successMsg }}</span>
      </div>

      <form v-if="step === 1" @submit.prevent="requestOtp" class="system-font">
        <div class="mb-5 position-relative">
          <label class="r-label">Địa chỉ Email đã đăng ký</label>
          <div class="input-group custom-input-group">
            <span class="input-group-text"><i class="bi bi-envelope"></i></span>
            <input type="email" v-model="email" class="form-control" placeholder="Nhập email của quý khách..." required :disabled="isLoading">
          </div>
        </div>

        <button type="submit" class="btn-royal-gold w-100 text-uppercase letter-spacing-1 fw-bold mb-4 py-3 shadow rounded-pill d-flex align-items-center justify-content-center" :disabled="isLoading">
          <span v-if="isLoading" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
          <i v-else class="bi bi-send-fill me-2 fs-5"></i>
          <span>{{ isLoading ? 'ĐANG XỬ LÝ YÊU CẦU...' : 'NHẬN MÃ XÁC THỰC (OTP)' }}</span>
        </button>
      </form>

      <form v-else-if="step === 2" @submit.prevent="resetPassword" class="system-font animate__animated animate__fadeIn">
        
        <div class="mb-4 text-center px-3">
          <label class="r-label d-block mb-3">NHẬP MÃ OTP 6 SỐ</label>
          <input type="text" v-model="form.otp" class="form-control otp-input text-center fw-bold letter-spacing-custom mx-auto shadow-sm" required maxlength="6" placeholder="· · · · · ·" :disabled="isLoading">
          <div class="form-text mt-3 small text-muted fw-medium" style="font-size: 11px;">Mã sẽ hết hạn sau 5 phút. Vui lòng kiểm tra cả hộp thư rác (Spam).</div>
        </div>

        <div class="mb-4 position-relative">
          <label class="r-label">Mật khẩu mới</label>
          <div class="input-group custom-input-group">
            <span class="input-group-text"><i class="bi bi-shield-lock"></i></span>
            <input type="password" v-model="form.newPassword" class="form-control" placeholder="Tối thiểu 6 ký tự..." required minlength="6" :disabled="isLoading">
          </div>
        </div>

        <div class="mb-5 position-relative">
          <label class="r-label">Xác nhận mật khẩu</label>
          <div class="input-group custom-input-group">
            <span class="input-group-text"><i class="bi bi-check-all fs-5"></i></span>
            <input type="password" v-model="form.confirmPassword" class="form-control" placeholder="Nhập lại mật khẩu mới..." required :disabled="isLoading" autocomplete="one-time-code">
          </div>
        </div>

        <button type="submit" class="btn-royal-gold w-100 text-uppercase letter-spacing-1 fw-bold mb-4 py-3 shadow rounded-pill d-flex align-items-center justify-content-center" :disabled="isLoading">
          <span v-if="isLoading" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
          <i v-else class="bi bi-shield-check me-2 fs-5"></i>
          <span>{{ isLoading ? 'ĐANG MÃ HÓA DỮ LIỆU...' : 'CẬP NHẬT MẬT KHẨU' }}</span>
        </button>
      </form>

      <div class="text-center pt-4 border-top border-gold-subtle system-font">
        <router-link to="/login" class="back-link text-decoration-none small text-uppercase letter-spacing-1 fw-bold text-muted hover-gold">
          <i class="bi bi-arrow-left me-1"></i> Trở về trang Đăng nhập
        </router-link>
      </div>

    </div>
  </div>
</template>

<script setup>
// GIỮ NGUYÊN 100% SCRIPT CỦA BẠN, KHÔNG SỬA ĐỔI BẤT KỲ LOGIC NÀO
import { ref, reactive } from 'vue';
import { useRouter } from 'vue-router';
import api from '@/api/index';

const router = useRouter();

const step = ref(1);
const isLoading = ref(false);
const errorMsg = ref('');
const successMsg = ref('');

const email = ref('');
const form = reactive({
  otp: '',
  newPassword: '',
  confirmPassword: ''
});

// BƯỚC 1: Gửi yêu cầu lấy OTP
const requestOtp = async () => {
  errorMsg.value = '';
  successMsg.value = '';
  isLoading.value = true;

  try {
    await api.post('/auth/forgot-password', { email: email.value });
    step.value = 2;
    successMsg.value = 'Mã bảo mật OTP đã được gửi thành công.';
  } catch (error) {
    if (error.response && error.response.data && error.response.data.error) {
      errorMsg.value = error.response.data.error;
    } else {
      errorMsg.value = 'Lỗi kết nối đến máy chủ.';
    }
  } finally {
    isLoading.value = false;
  }
};

// BƯỚC 2: Cập nhật mật khẩu mới
const resetPassword = async () => {
  errorMsg.value = '';
  successMsg.value = '';

  if (form.newPassword !== form.confirmPassword) {
    errorMsg.value = 'Mật khẩu xác nhận không trùng khớp!';
    return;
  }

  isLoading.value = true;

  try {
    const payload = {
      email: email.value,
      otp: form.otp,
      newPassword: form.newPassword
    };

    const res = await api.post('/auth/reset-password', payload);
    
    successMsg.value = res.data.message || 'Thiết lập mật khẩu thành công!';
    
    // Đổi pass xong, đẩy về Login sau 2 giây
    setTimeout(() => {
      router.push('/login');
    }, 2000);

  } catch (error) {
    if (error.response && error.response.data && error.response.data.error) {
      errorMsg.value = error.response.data.error;
    } else {
      errorMsg.value = 'Mã OTP không hợp lệ hoặc đã hết hạn.';
    }
  } finally {
    isLoading.value = false;
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   GIAO DIỆN BẠCH KIM & VÀNG (WHITE MARBLE & GOLD)
========================================== */
.forgot-password-container {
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

/* WRAPPER FORM */
.forgot-wrapper {
  width: 100%;
  max-width: 480px;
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
.custom-alert-success { 
  background: #fdfbf7; border: 1px solid #D4AF37; 
  border-left: 4px solid #D4AF37; color: #B38728; 
}

/* LABEL & INPUTS (STEP 1 & 2) */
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

/* INPUT OTP (STEP 2) */
.otp-input {
  border: 1px solid #D4AF37;
  border-radius: 12px;
  font-size: 28px;
  padding: 15px;
  transition: all 0.3s ease;
  color: #111;
  background: #fff;
  max-width: 250px;
}
.otp-input:focus { 
  border-color: #B38728; 
  box-shadow: 0 0 15px rgba(212, 175, 55, 0.2); 
  outline: none; 
}
.letter-spacing-custom { letter-spacing: 0.4em; }

/* TRỞ VỀ ĐĂNG NHẬP */
.back-link { transition: all 0.3s; position: relative; font-size: 12px; }
.hover-gold:hover { color: #B38728 !important; }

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
  .forgot-wrapper { padding: 3rem 2rem; border: none; box-shadow: 0 10px 30px rgba(0,0,0,0.08) !important; }
}
</style>