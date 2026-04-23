<template>
  <div class="register-container d-flex align-items-center justify-content-center animate__animated animate__fadeIn">
    
    <div class="register-wrapper bg-white shadow-lg rounded-4 animate__animated animate__fadeInUp">
      
      <div v-if="step === 1">
        
        <div class="text-center mb-5">
          <div class="royal-logo-circle mx-auto mb-3 shadow-sm d-flex align-items-center justify-content-center">
            <i class="bi bi-person-badge-fill gold-text fs-2"></i>
          </div>
          <h2 class="luxury-title fw-bold text-dark letter-spacing-1 mb-1">GOLDEN <span class="gold-text-gradient">EMPIRE</span></h2>
          <p class="text-muted small mb-0 fw-bold letter-spacing-2 system-font mt-2" style="font-size: 10px;">KHỞI TẠO THẺ THÀNH VIÊN VIP</p>
        </div>

        <div v-if="errorMsg" class="alert custom-alert-danger mb-4 rounded-3 d-flex align-items-center shadow-sm animate__animated animate__shakeX system-font">
          <i class="bi bi-exclamation-triangle-fill me-3 fs-5"></i> 
          <span class="small fw-bold letter-spacing-1 text-uppercase">{{ errorMsg }}</span>
        </div>

        <form @submit.prevent="submitRegister" class="system-font">
          
          <div class="mb-4 position-relative">
            <label class="r-label">Họ và tên của quý khách</label>
            <div class="input-group custom-input-group">
              <span class="input-group-text"><i class="bi bi-person-vcard"></i></span>
              <input type="text" v-model="form.fullName" class="form-control" placeholder="Nhập tên đầy đủ..." required :disabled="isLoading">
            </div>
          </div>

          <div class="mb-4 position-relative">
            <label class="r-label">Địa chỉ Email</label>
            <div class="input-group custom-input-group">
              <span class="input-group-text"><i class="bi bi-envelope"></i></span>
              <input type="email" v-model="form.email" class="form-control" placeholder="email@domain.com" required :disabled="isLoading">
            </div>
          </div>

          <div class="mb-5 position-relative">
            <label class="r-label">Mật khẩu bảo mật</label>
            <div class="input-group custom-input-group">
              <span class="input-group-text"><i class="bi bi-shield-lock"></i></span>
              <input type="password" v-model="form.password" class="form-control" required minlength="6" placeholder="Tối thiểu 6 ký tự..." :disabled="isLoading">
            </div>
            <div class="form-text small mt-2 fw-medium text-muted" style="font-size: 11px;">
              <i class="bi bi-info-circle gold-text me-1"></i> Khuyến nghị sử dụng chữ hoa, số và ký tự đặc biệt.
            </div>
          </div>
          
          <button type="submit" class="btn-royal-gold w-100 text-uppercase letter-spacing-1 fw-bold mb-4 py-3 shadow rounded-pill d-flex align-items-center justify-content-center" :disabled="isLoading">
            <span v-if="isLoading" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
            <i v-else class="bi bi-person-plus-fill me-2 fs-5"></i>
            <span>{{ isLoading ? 'ĐANG MÃ HÓA DỮ LIỆU...' : 'KHỞI TẠO HỒ SƠ VIP' }}</span>
          </button>
        </form>
        
        <div class="text-center pt-4 border-top border-gold-subtle opacity-75 system-font">
          <span class="text-muted text-uppercase letter-spacing-1 fw-medium" style="font-size: 11px;">Đã sở hữu tài khoản?</span><br>
          <router-link to="/login" class="register-link text-decoration-none fw-bold mt-2 d-inline-block text-uppercase letter-spacing-1">Đăng nhập hệ thống</router-link>
        </div>

      </div>

      <div v-else-if="step === 2" class="animate__animated animate__fadeIn">
        
        <div class="text-center mb-5">
          <div class="royal-logo-circle mx-auto mb-4 shadow-sm d-flex align-items-center justify-content-center" style="width: 80px; height: 80px;">
            <i class="bi bi-envelope-paper-heart gold-text display-5"></i>
          </div>
          <h2 class="luxury-title fw-bold text-dark letter-spacing-1 mb-3 text-uppercase">Xác thực danh tính</h2>
          <p class="text-muted small letter-spacing-1 lh-lg system-font fw-medium">Mã bảo mật OTP đã được gửi đến email:<br><strong class="text-dark border-bottom border-gold-subtle pb-1 fs-6">{{ form.email }}</strong></p>
        </div>

        <div v-if="errorMsg" class="alert custom-alert-danger mb-4 rounded-3 d-flex align-items-center shadow-sm animate__animated animate__shakeX system-font">
          <i class="bi bi-exclamation-triangle-fill me-3 fs-5"></i> 
          <span class="small fw-bold letter-spacing-1 text-uppercase">{{ errorMsg }}</span>
        </div>
        
        <div v-if="successMsg" class="alert custom-alert-success mb-4 rounded-3 d-flex align-items-center shadow-sm animate__animated animate__fadeInDown system-font">
          <i class="bi bi-check-circle-fill me-3 fs-5"></i> 
          <span class="small fw-bold letter-spacing-1 text-uppercase">{{ successMsg }}</span>
        </div>

        <form @submit.prevent="submitVerify" class="system-font">
          <div class="mb-5 text-center px-3">
            <label class="r-label d-block mb-3">NHẬP MÃ OTP 6 SỐ</label>
            <input type="text" v-model="otpCode" class="form-control otp-input text-center fw-bold letter-spacing-custom mx-auto shadow-sm" required maxlength="6" placeholder="· · · · · ·" :disabled="isLoading">
            <div class="form-text mt-3 small text-muted fw-medium" style="font-size: 11px;">Mã sẽ hết hạn sau 5 phút. Vui lòng kiểm tra cả hộp thư rác (Spam).</div>
          </div>
          
          <button type="submit" class="btn-royal-gold w-100 text-uppercase letter-spacing-1 fw-bold mb-4 py-3 shadow rounded-pill d-flex align-items-center justify-content-center" :disabled="isLoading">
            <span v-if="isLoading" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
            <i v-else class="bi bi-shield-check me-2 fs-5"></i>
            <span>{{ isLoading ? 'ĐANG ĐỐI CHIẾU...' : 'XÁC NHẬN & ĐĂNG NHẬP' }}</span>
          </button>
        </form>

        <div class="text-center pt-4 border-top border-gold-subtle system-font">
          <button @click="step = 1" class="btn btn-link text-muted text-decoration-none small text-uppercase letter-spacing-1 hover-gold fw-bold" :disabled="isLoading">
            <i class="bi bi-arrow-left me-2"></i> Trở lại sửa Email
          </button>
        </div>
        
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

const form = reactive({
  fullName: '',
  email: '',
  password: ''
});

const otpCode = ref('');

const submitRegister = async () => {
  errorMsg.value = '';
  isLoading.value = true;
  
  try {
    await api.post('/auth/register', form);
    step.value = 2; 
  } catch (error) {
    console.error("Lỗi đăng ký:", error);
    if (error.response && error.response.data && error.response.data.error) {
      errorMsg.value = error.response.data.error;
    } else {
      errorMsg.value = 'Lỗi hệ thống. Vui lòng thử lại sau.';
    }
  } finally {
    isLoading.value = false;
  }
};

const submitVerify = async () => {
  errorMsg.value = '';
  successMsg.value = '';
  isLoading.value = true;
  
  try {
    const payload = {
      email: form.email,
      otp: otpCode.value
    };

    const res = await api.post('/auth/verify-otp', payload);
    
    successMsg.value = res.data.message || 'Xác thực hồ sơ VIP thành công!';
    
    setTimeout(() => {
      router.push('/login');
    }, 2000);

  } catch (error) {
    console.error("Lỗi xác thực:", error);
    if (error.response && error.response.data && error.response.data.error) {
      errorMsg.value = error.response.data.error;
    } else {
      errorMsg.value = 'Mã xác thực không hợp lệ hoặc đã hết hạn.';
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
.register-container {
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
.register-wrapper {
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

/* LABEL & INPUTS (STEP 1) */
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

/* ĐĂNG NHẬP & TRỞ LẠI */
.register-link { color: #111; transition: all 0.3s; position: relative; font-size: 13px;}
.register-link::after { content: ''; position: absolute; bottom: -4px; left: 0; width: 0; height: 2px; background: #D4AF37; transition: width 0.3s ease; }
.register-link:hover { color: #D4AF37; }
.register-link:hover::after { width: 100%; }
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
  .register-wrapper { padding: 3rem 2rem; border: none; box-shadow: 0 10px 30px rgba(0,0,0,0.08) !important; }
}
</style>