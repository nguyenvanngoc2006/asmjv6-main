<template>
  <div class="admin-users-page p-4 p-md-5 custom-scrollbar animate__animated animate__fadeIn">
    
    <div class="d-flex justify-content-between align-items-center mb-5 flex-wrap gap-4 border-bottom-gold pb-4">
      <div class="d-flex align-items-center">
        <div class="royal-logo-circle me-3 shadow-sm d-flex align-items-center justify-content-center">
          <i class="bi bi-people-fill gold-text fs-4"></i>
        </div>
        <div>
          <h2 class="luxury-title mb-0">QUẢN LÝ <span class="gold-text-gradient">HỒ SƠ</span></h2>
          <p class="text-muted small mb-0 fw-bold letter-spacing-2 system-font mt-1" style="font-size: 11px;">HỆ THỐNG ĐIỀU HÀNH GOLDEN EMPIRE</p>
        </div>
      </div>
      <button class="btn btn-royal-gold rounded-pill fw-bold shadow-sm px-4 py-2 text-uppercase letter-spacing-1 d-flex align-items-center system-font" @click="openModal(null)">
        <i class="bi bi-person-plus-fill me-2"></i>Thêm Hồ Sơ
      </button>
    </div>

    <div class="users-area">
      <div class="table-responsive px-2 pb-3">
        <table class="table luxury-card-table align-middle mb-0">
          <thead>
            <tr>
              <th class="ps-4 text-uppercase letter-spacing-1">Khách hàng</th>
              <th class="text-uppercase letter-spacing-1">Thông tin liên lạc</th>
              <th class="text-center text-uppercase letter-spacing-1">Phân quyền</th>
              <th class="text-center text-uppercase letter-spacing-1">Trạng thái</th>
              <th class="text-end pe-4 text-uppercase letter-spacing-1">Tác vụ</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="user in users" :key="user.id!" class="user-row animate__animated animate__fadeInUp">
              
              <td class="ps-4 py-3">
                <div class="d-flex align-items-center">
                  <div class="avatar-royal d-flex align-items-center justify-content-center shadow-sm me-3">
                    {{ getInitial(user.fullName) }}
                  </div>
                  <div>
                    <h6 class="fw-bold mb-1 text-dark system-font fs-6 title-hover">{{ user.fullName }}</h6>
                    <span class="id-tag system-font">ID: #{{ user.id }}</span>
                  </div>
                </div>
              </td>
              
              <td class="py-3 system-font">
                <div class="d-flex flex-column gap-1">
                  <span class="text-dark small fw-bold"><i class="bi bi-envelope-fill me-2 gold-text"></i>{{ user.email }}</span>
                  <span class="text-muted small"><i class="bi bi-telephone-fill me-2 gold-text opacity-50"></i>{{ user.phoneNumber || 'Chưa cập nhật' }}</span>
                </div>
              </td>
              
              <td class="py-3 text-center system-font">
                <span :class="user.role === 'ROLE_ADMIN' || user.role === 'ADMIN' ? 'role-pill badge-admin' : 'role-pill badge-user'">
                  <i :class="user.role === 'ROLE_ADMIN' || user.role === 'ADMIN' ? 'bi bi-shield-lock-fill me-1' : 'bi bi-person-badge me-1'"></i>
                  {{ user.role === 'ROLE_ADMIN' || user.role === 'ADMIN' ? 'Quản Trị' : 'Thành Viên' }}
                </span>
              </td>
              
              <td class="py-3 text-center system-font">
                <span v-if="user.enabled" class="status-pill bg-success-light">
                  <i class="bi bi-check2-circle me-1"></i>Hoạt động
                </span>
                <span v-else class="status-pill bg-danger-light">
                  <i class="bi bi-lock-fill me-1"></i>Đang khóa
                </span>
              </td>
              
              <td class="text-end pe-4 py-3">
                <div class="d-flex justify-content-end gap-2 action-btns">
                  <button @click="openModal(user)" class="btn-r btn-r-edit shadow-sm" title="Cập nhật hồ sơ">
                    <i class="bi bi-pencil-square"></i>
                  </button>
                  
                  <button @click="user.id && toggleStatus(user)" 
                          class="btn-r shadow-sm" 
                          :class="[
                            user.enabled ? 'btn-r-delete text-danger' : 'btn-r-unlock text-success',
                            { 'opacity-50 cursor-not-allowed': user.role === 'ROLE_ADMIN' || user.role === 'ADMIN' }
                          ]" 
                          :disabled="user.role === 'ROLE_ADMIN' || user.role === 'ADMIN'"
                          :title="(user.role === 'ROLE_ADMIN' || user.role === 'ADMIN') ? 'Không thể khóa Quản trị viên' : (user.enabled ? 'Khóa tài khoản' : 'Mở khóa')">
                    <i :class="user.enabled ? 'bi bi-lock-fill' : 'bi bi-unlock-fill'"></i>
                  </button>
                </div>
              </td>

            </tr>
            
            <tr v-if="users.length === 0">
              <td colspan="5" class="text-center py-5">
                <div class="py-5 d-flex flex-column align-items-center bg-white rounded-4 border shadow-sm">
                  <div class="spinner-royal mb-3"></div>
                  <p class="text-muted fst-italic mb-0 system-font text-uppercase letter-spacing-1 small">Hệ thống đang tải danh sách hồ sơ...</p>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <div v-if="showModal" class="modal fade show" style="display: block; background: rgba(0,0,0,0.5); z-index: 1050; backdrop-filter: blur(4px);">
      <div class="modal-dialog modal-lg modal-dialog-centered">
        <div class="modal-content border-0 shadow-lg royal-modal-white">
          
          <div class="modal-header border-bottom-gold bg-fdf px-4 py-3">
            <h5 class="modal-title luxury-title fw-bold text-uppercase letter-spacing-1 text-dark">
              <i class="bi bi-person-vcard gold-text me-2"></i>{{ form.id ? 'Cập nhật hồ sơ' : 'Khởi tạo hồ sơ mới' }}
            </h5>
            <button type="button" class="btn-close shadow-none" @click="showModal = false"></button>
          </div>
          
          <div class="modal-body p-4 p-md-5 bg-white system-font">
            <form @submit.prevent="handleSave">
              <div class="row g-4">
                
                <div class="col-md-6">
                  <label class="r-label">Họ và tên</label>
                  <input type="text" v-model="form.fullName" class="r-input" placeholder="Nhập đầy đủ họ tên..." required>
                </div>
                
                <div class="col-md-6">
                  <label class="r-label">Số điện thoại</label>
                  <input type="text" v-model="form.phoneNumber" class="r-input" placeholder="09xx...">
                </div>
                
                <div class="col-md-6">
                  <label class="r-label">Định danh Email</label>
                  <input type="email" v-model="form.email" class="r-input" placeholder="email@domain.com" required>
                </div>
                
                <div class="col-md-6">
                  <label class="r-label d-flex justify-content-between">
                    Mật khẩu bảo mật <span class="text-danger text-lowercase fst-italic letter-spacing-0" style="font-size: 10px;">*Bỏ trống nếu giữ nguyên</span>
                  </label>
                  <input type="password" v-model="form.password" class="r-input" placeholder="Nhập mật khẩu (Nếu có)...">
                </div>
                
                <div class="col-md-12">
                  <label class="r-label">Địa chỉ liên hệ</label>
                  <input type="text" v-model="form.address" class="r-input" placeholder="Số nhà, đường, quận/huyện...">
                </div>

                <div class="col-md-12 mt-4 pt-4 border-top border-dashed">
                  <div class="row g-4 bg-marble-light p-4 rounded-3 border border-gold-subtle">
                    
                    <div class="col-md-6">
                      <label class="r-label">Phân quyền hệ thống</label>
                      <select v-model="form.role" class="r-input fw-bold" :disabled="(form.role === 'ROLE_ADMIN' || form.role === 'ADMIN') && form.id !== null">
                        <option value="ROLE_USER">Khách hàng / Thành viên</option>
                        <option value="ROLE_ADMIN">Quản trị viên (ADMIN)</option>
                      </select>
                      <small v-if="(form.role === 'ROLE_ADMIN' || form.role === 'ADMIN') && form.id !== null" class="text-danger d-block mt-2 fst-italic fw-bold" style="font-size: 10px;">* Không thể hạ cấp Quản trị viên hiện tại.</small>
                    </div>
                    
                    <div class="col-md-6 d-flex flex-column justify-content-center pl-md-4">
                      <label class="r-label">Trạng thái hồ sơ</label>
                      <div class="form-check form-switch mt-2 d-flex align-items-center">
                        <input class="form-check-input custom-switch m-0" type="checkbox" v-model="form.enabled" id="u_enabled" :disabled="form.role === 'ROLE_ADMIN' || form.role === 'ADMIN'">
                        <label class="form-check-label fw-bold ms-3" for="u_enabled" :class="form.enabled ? 'text-success' : 'text-danger'">
                          {{ form.enabled ? 'Cho phép hoạt động' : 'Tạm khóa truy cập' }}
                        </label>
                      </div>
                    </div>
                    
                  </div>
                </div>

              </div>
              
              <div class="mt-5 pt-2 d-flex justify-content-end gap-3 align-items-center">
                <button type="button" class="btn btn-light rounded-pill px-4 py-2 fw-bold text-uppercase letter-spacing-1 text-muted border" @click="showModal = false">Hủy bỏ</button>
                <button type="submit" class="btn btn-royal-gold rounded-pill fw-bold px-5 py-2 shadow-sm text-uppercase letter-spacing-1" :disabled="isLoading">
                  <span v-if="isLoading" class="spinner-border spinner-border-sm me-2"></span>
                  <i v-else class="bi bi-shield-check me-2"></i> Lưu hồ sơ
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue';
import api from '@/api/index';

interface User {
  id: number | null;
  fullName: string;
  email: string;
  phoneNumber: string;
  password?: string;
  address: string;
  role: 'ROLE_USER' | 'ROLE_ADMIN' | 'ADMIN';
  enabled: boolean;
}

const users = ref<User[]>([]);
const showModal = ref(false);
const isLoading = ref(false);

const form = reactive<User>({
  id: null,
  fullName: '',
  email: '',
  phoneNumber: '',
  password: '',
  address: '',
  role: 'ROLE_USER',
  enabled: true
});

const getInitial = (name: string | null | undefined) => {
  if (name && name.length > 0) {
    return name.charAt(0).toUpperCase();
  }
  return 'U';
};

const fetchUsers = async () => {
  try {
    const res = await api.get<User[]>('/admin/users');
    users.value = res.data;
  } catch (e) {
    console.error("Không thể load danh sách user");
  }
};

onMounted(fetchUsers);

const openModal = (user: User | null = null) => {
  if (user) {
    Object.assign(form, user, { password: '' });
  } else {
    Object.assign(form, { id: null, fullName: '', email: '', phoneNumber: '', password: '', address: '', role: 'ROLE_USER', enabled: true });
  }
  showModal.value = true;
};

const handleSave = async () => {
  // 1. Kiểm tra nhanh trước khi gửi lên Backend
  if (!form.fullName || !form.email) {
    alert("Vui lòng điền đầy đủ Họ tên và Email!");
    return;
  }

  // 2. Nếu là THÊM MỚI (id === null), bắt buộc hoặc nhắc nhở nhập mật khẩu
  if (!form.id && (!form.password || form.password.trim().length < 6)) {
    const confirmDefault = confirm("Mật khẩu đang trống hoặc quá ngắn. Hệ thống sẽ gán mật khẩu mặc định là '123456'. Tiếp tục?");
    if (!confirmDefault) return;
    form.password = '123456'; // Gán tạm để gửi lên
  }

  isLoading.value = true;
  try {
    // 3. Gửi dữ liệu
    await api.post('/admin/users/save', form);
    
    // 4. Thành công: Đóng modal và tải lại danh sách
    showModal.value = false;
    await fetchUsers();
    
    // Reset lại mật khẩu trong form để lần sau mở ra không bị dính pass cũ
    form.password = ''; 
    
  } catch (e: any) {
    // Hiển thị lỗi chi tiết từ Backend nếu có
    const msg = e.response?.data?.message || "Lỗi hệ thống khi lưu hồ sơ!";
    alert(msg);
  } finally {
    isLoading.value = false;
  }
};

const toggleStatus = async (user: User) => {
  if (user.role === 'ROLE_ADMIN' || user.role === 'ADMIN') {
    alert("Cảnh báo bảo mật: Tuyệt đối không được phép khóa tài khoản Quản trị viên!");
    return;
  }

  if (confirm(`Xác nhận thay đổi trạng thái truy cập của hồ sơ này?`)) {
    try {
      await api.get(`/admin/users/toggle-status/${user.id}`);
      await fetchUsers();
    } catch (e) {
      alert("Lỗi thao tác!");
    }
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   BẠCH KIM SANG TRỌNG (WHITE MARBLE & GOLD)
========================================== */
.admin-users-page {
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
.letter-spacing-0 { letter-spacing: 0px !important; }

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
.user-row { box-shadow: 0 2px 8px rgba(0,0,0,0.03); }
.user-row:hover { transform: translateY(-4px); box-shadow: 0 10px 25px rgba(179, 135, 40, 0.1) !important; z-index: 1; position: relative; }
.luxury-card-table td { padding: 18px 15px; border-top: 1px solid transparent; border-bottom: 1px solid transparent; }
.luxury-card-table td:first-child { border-left: 3px solid transparent; border-top-left-radius: 12px; border-bottom-left-radius: 12px; }
.luxury-card-table tr:hover td:first-child { border-left-color: #D4AF37; }
.luxury-card-table td:last-child { border-right: 1px solid transparent; border-top-right-radius: 12px; border-bottom-right-radius: 12px; }

/* TRONG BẢNG: AVATAR & TEXT */
.avatar-royal {
  width: 48px; height: 48px;
  background: #fdfbf7; color: #D4AF37; border: 1px solid #e8dcc4;
  border-radius: 12px; font-size: 18px; font-weight: 800;
  font-family: 'Cinzel', serif;
}

.id-tag { font-size: 10px; background: #f8f8f8; padding: 2px 8px; border-radius: 4px; color: #888; font-weight: 600; }
.title-hover { transition: color 0.3s; }
.user-row:hover .title-hover { color: #B38728 !important; }

/* TRẠNG THÁI / PHÂN QUYỀN */
.role-pill { 
  font-size: 11px; font-weight: 800; padding: 5px 12px; border-radius: 6px; 
  text-transform: uppercase; letter-spacing: 1px; display: inline-block;
}
.badge-admin { background: #111; color: #D4AF37; }
.badge-user { background: #f8f9fa; color: #666; border: 1px solid #eee;}

.status-pill { 
  font-size: 11px; font-weight: 700; padding: 6px 16px; border-radius: 50px; 
  display: inline-flex; align-items: center; justify-content: center;
  gap: 6px; white-space: nowrap; letter-spacing: 0.5px;
}
.bg-success-light { background: #e6f7ed; color: #1e7e34; border: 1px solid #c3e6cb;}
.bg-danger-light { background: #feebeb; color: #dc3545; border: 1px solid #f5c6cb;}

/* NÚT THAO TÁC (CIRCULAR) */
.btn-r {
  width: 36px; height: 36px; border-radius: 50%; border: 1px solid #eee;
  background: #fff; color: #666; transition: 0.3s; display: inline-flex; align-items: center; justify-content: center;
}
.btn-r:hover:not(:disabled) { transform: scale(1.1); color: #fff !important; border-color: transparent; }
.btn-r-edit:hover:not(:disabled) { background: #007bff; }
.btn-r-delete:hover:not(:disabled) { background: #dc3545; }
.btn-r-unlock:hover:not(:disabled) { background: #1e7e34; }
.cursor-not-allowed { cursor: not-allowed !important; }

/* NÚT GOLD CHÍNH & FORM */
.btn-royal-gold {
  background: linear-gradient(135deg, #D4AF37 0%, #AA771C 100%);
  color: #fff !important; border: none; font-weight: 700; transition: all 0.4s;
  font-size: 13px;
}
.btn-royal-gold:hover:not(:disabled) {
  transform: translateY(-2px); box-shadow: 0 6px 15px rgba(179, 135, 40, 0.4) !important;
}

/* MODAL TRẮNG SANG TRỌNG */
.royal-modal-white { border-radius: 16px; overflow: hidden; border: none; }
.bg-fdf { background: #fdfbf7; }
.bg-marble-light { background: #fcfcfc url('https://www.transparenttextures.com/patterns/white-marble.png'); }

.r-label { font-size: 11px; font-weight: 800; color: #888; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 8px; display: block; }
.r-input {
  width: 100%; background: #fcfcfc; border: 1px solid #e0e0e0; padding: 12px 15px;
  border-radius: 8px; font-size: 13px; transition: 0.3s; color: #333;
}
.r-input:focus { border-color: #D4AF37; background: #fff; outline: none; box-shadow: 0 0 0 0.25rem rgba(212, 175, 55, 0.15); }
.r-input:disabled { background: #f0f0f0; color: #888; border-color: #eee; cursor: not-allowed; }

/* Toggle Switch (Nút gạt trạng thái) */
.custom-switch { width: 3.5em !important; height: 1.75em !important; cursor: pointer; border-color: #ccc; }
.custom-switch:checked { background-color: #1e7e34; border-color: #1e7e34; }
.custom-switch:focus { box-shadow: 0 0 0 0.25rem rgba(30, 126, 52, 0.25); border-color: #1e7e34; }
.custom-switch:disabled { cursor: not-allowed; opacity: 0.6; }

/* SPINNER */
.spinner-royal { width: 40px; height: 40px; border: 3px solid #eee; border-top-color: #D4AF37; border-radius: 50%; animation: spin 1s linear infinite; margin: 0 auto; }
@keyframes spin { to { transform: rotate(360deg); } }

/* Scrollbar đẹp */
.custom-scrollbar::-webkit-scrollbar { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track { background: #f1f1f1; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: #D4AF37; border-radius: 10px; }
</style>