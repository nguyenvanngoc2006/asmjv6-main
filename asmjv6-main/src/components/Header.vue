<template>
  <div>
    <div v-if="isAuthenticated && isAdmin && isAdminRoute" 
         class="d-flex flex-column flex-shrink-0 p-3 admin-sidebar-royal shadow-lg" 
         style="width: 280px; position: fixed; top: 0; bottom: 0; left: 0; z-index: 1050;">
        
        <router-link to="/admin/dashboard" class="d-flex align-items-center mb-4 text-white text-decoration-none px-2 mt-3 brand-container-admin">
            <div class="brand-icon-wrapper me-3">
              <i class="bi bi-crown-fill gold-text-gradient"></i>
            </div>
            <div class="d-flex flex-column">
              <span class="fs-5 fw-bold royal-font letter-spacing-2 gold-text-gradient">Golden Empire Admin</span>
              <span class="extra-small text-muted-royal letter-spacing-1">Hệ Thống Điều Hành</span>
            </div>
        </router-link>

        <div class="sidebar-divider mb-4"></div>

        <ul class="nav nav-pills flex-column mb-auto admin-nav-custom">
            <li class="nav-item">
              <router-link to="/admin/dashboard" class="nav-link-custom" active-class="active">
                <div class="icon-box"><i class="bi bi-grid-fill"></i></div>
                <span>Tổng quan</span>
              </router-link>
            </li>
            <li>
              <router-link to="/admin/products" class="nav-link-custom" active-class="active">
                <div class="icon-box"><i class="bi bi-box-seam-fill"></i></div>
                <span>Sản phẩm</span>
              </router-link>
            </li>
            <li>
              <router-link to="/admin/categories" class="nav-link-custom" active-class="active">
                <div class="icon-box"><i class="bi bi-tags-fill"></i></div>
                <span>Danh mục</span>
              </router-link>
            </li>
            <li>
              <router-link to="/admin/users" class="nav-link-custom" active-class="active">
                <div class="icon-box"><i class="bi bi-people-fill"></i></div>
                <span>Người dùng</span>
              </router-link>
            </li>
            <li>
              <router-link to="/admin/orders" class="nav-link-custom" active-class="active">
                <div class="icon-box"><i class="bi bi-cart-check-fill"></i></div>
                <span>Đơn hàng</span>
              </router-link>
            </li>
            <li>
              <router-link to="/admin/chat" class="nav-link-custom" active-class="active">
                <div class="icon-box"><i class="bi bi-chat-dots-fill"></i></div>
                <span>Tư vấn khách hàng</span>
              </router-link>
            </li>
            <li>
              <router-link to="/admin/stats" class="nav-link-custom" active-class="active">
                <div class="icon-box"><i class="bi bi-bar-chart-fill"></i></div>
                <span>Thống kê</span>
              </router-link>
            </li>

            <li class="mt-5 pt-4">
                <router-link to="/" class="nav-link-custom exit-link">
                  <div class="icon-box"><i class="bi bi-box-arrow-up-right"></i></div>
                  <span>Xem Website</span>
                </router-link>
            </li>
        </ul>

        <div class="sidebar-ornament">⚜</div>
    </div>

    <nav v-if="!isAdminRoute" class="navbar navbar-expand-lg navbar-royal-marble fixed-top py-2 shadow-sm">
        <div class="container-fluid px-4 px-lg-5">
            <div class="d-flex w-100 align-items-center">
                <div class="header-left">
                    <router-link class="text-decoration-none" to="/">
                        <div class="logo-wrapper">
                            <i class="bi bi-crown-fill gold-crown-icon"></i>
                            <span class="gold-text-brand serif-font">GOLDEN EMPIRE</span>
                            <span class="sub-text-watch montserrat-font">WATCH</span>
                        </div>
                    </router-link>
                </div>

                <button class="navbar-toggler border-0 shadow-none text-gold d-lg-none ms-auto" type="button" data-bs-toggle="collapse" data-bs-target="#navbarMain">
                    <i class="bi bi-list fs-1"></i>
                </button>

                <div class="collapse navbar-collapse d-lg-flex" id="navbarMain">
                    <div class="header-center mx-auto">
                        <ul class="navbar-nav align-items-center gap-2 gap-xl-4 flex-nowrap">
                            <li class="nav-item">
                                <router-link class="nav-link nav-link-royal" to="/" active-class="active-box">TRANG CHỦ</router-link>
                            </li>
                            <li class="nav-item">
                                <router-link class="nav-link nav-link-royal" to="/products" active-class="active-box">BỘ SƯU TẬP</router-link>
                            </li>
                            <li class="nav-item">
                                <router-link class="nav-link nav-link-royal" to="/cart" active-class="active-box">GIỎ HÀNG</router-link>
                            </li>
                            <li class="nav-item">
                                <a class="nav-link nav-link-royal" href="#footer-contact">LIÊN HỆ</a>
                            </li>
                        </ul>
                    </div>

                    <div class="header-right d-flex align-items-center justify-content-end gap-3 mt-3 mt-lg-0">
                        <router-link to="/products" class="action-icon-royal">
                            <i class="bi bi-search thin-icon"></i>
                        </router-link>
                        
                        <div class="action-icon-royal custom-crest-wrapper">
                            <div class="crest-bg"></div>
                            <i class="bi bi-shield-fill crest-inner-icon"></i>
                        </div>

                        <router-link to="/cart" class="action-icon-royal position-relative me-2">
                            <i class="bi bi-bag thin-icon"></i>
                            <span class="cart-badge-royal">{{ cartStore.totalQuantity }}</span>
                        </router-link>

                        <div class="vr" style="color: #b8903c; opacity: 0.3; height: 25px;"></div>

                        <div class="user-zone d-flex align-items-center ms-1">
                            <div v-if="!isAuthenticated">
                                <router-link to="/login" class="auth-link small text-uppercase">Đăng nhập</router-link>
                            </div>
                            <div v-else class="dropdown">
                                <a class="action-icon-royal dropdown-toggle d-flex align-items-center text-decoration-none m-0" 
                                   href="javascript:void(0)" id="userDropdown" data-bs-toggle="dropdown" aria-expanded="false">
                                    <div class="wax-seal-container me-1">
                                        <div class="wax-seal-border"></div>
                                        <i class="bi bi-person-fill wax-seal-icon"></i>
                                    </div>
                                    <i class="bi bi-caret-down-fill ms-1" style="font-size: 0.6rem; color: #111;"></i>
                                </a>
                                <ul class="dropdown-menu dropdown-menu-end dropdown-menu-royal" aria-labelledby="userDropdown">
                                    <li><h6 class="dropdown-header text-uppercase gold-text-bright small fw-bold border-bottom pb-2 mb-2">Xin chào, {{ currentUser }}</h6></li>
                                    <li><router-link class="dropdown-item" to="/profile"><i class="bi bi-person me-2 text-muted"></i> Hồ sơ cá nhân</router-link></li>
                                    <li><router-link class="dropdown-item" to="/orders"><i class="bi bi-clock-history me-2 text-muted"></i> Lịch sử giao dịch</router-link></li>
                                    <li v-if="isAdmin">
                                      <hr class="dropdown-divider-royal">
                                      <router-link class="dropdown-item gold-text fw-bold bg-light" to="/admin/dashboard"><i class="bi bi-shield-lock-fill me-2"></i> Quản trị hệ thống</router-link>
                                    </li>
                                    <li><hr class="dropdown-divider-royal mt-2 mb-2"></li>
                                    <li>
                                      <button @click="logout" class="dropdown-item text-danger fw-bold border-0 bg-transparent w-100 text-start">
                                        <i class="bi bi-box-arrow-right me-2"></i> Đăng xuất
                                      </button>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </nav>
  </div>
</template>

<script setup lang="ts">
/* GIỮ NGUYÊN PHẦN SCRIPT CỦA BẠN */
import { computed, ref, onMounted, watch, nextTick } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useCartStore } from '@/stores/cartStore'
// @ts-ignore
import { Dropdown } from 'bootstrap'

const route = useRoute()
const router = useRouter()
const cartStore = useCartStore()

const isAuthenticated = ref(false)
const isAdmin = ref(false)
const currentUser = ref('Khách hàng')

const initDropdowns = () => {
  const dropdownElementList = [].slice.call(document.querySelectorAll('.dropdown-toggle'))
  dropdownElementList.map((dropdownToggleEl) => {
    return new Dropdown(dropdownToggleEl)
  })
}

const checkAuth = () => {
  const token = localStorage.getItem('token')
  const role = localStorage.getItem('role')
  const user = JSON.parse(localStorage.getItem('user') || '{}')

  if (token) {
    isAuthenticated.value = true
    isAdmin.value = (role === 'ROLE_ADMIN' || role === 'ADMIN')
    currentUser.value = user.fullName || 'Thành viên'
  } else {
    isAuthenticated.value = false
    isAdmin.value = false
  }
}

const isAdminRoute = computed(() => route.path.startsWith('/admin'))

const logout = () => {
  localStorage.clear()
  isAuthenticated.value = false
  isAdmin.value = false
  cartStore.clearCart();
  router.push('/login')
}

watch([isAuthenticated, isAdminRoute], async () => {
  await nextTick()
  initDropdowns()
})

onMounted(async () => {
  checkAuth()
  await nextTick()
  initDropdowns()
})
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@700;900&family=Montserrat:wght@500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap');

/* ==========================================
   ADMIN SIDEBAR - PHONG CÁCH HOÀNG GIA MỚI
========================================== */
.admin-sidebar-royal {
  background: linear-gradient(180deg, #0a0a0a 0%, #151515 100%);
  border-right: 1px solid #2a2212;
  backdrop-filter: blur(10px);
  box-shadow: 10px 0 30px rgba(0, 0, 0, 0.5) !important;
}

/* Brand Section */
.brand-icon-wrapper {
  width: 45px; height: 45px;
  background: rgba(184, 144, 60, 0.1);
  border: 1px solid rgba(184, 144, 60, 0.3);
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.5rem;
}

.gold-text-gradient {
  background: linear-gradient(to bottom, #fbf5b7 0%, #d4af37 50%, #aa771c 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.text-muted-royal { color: #888; font-size: 0.65rem; }
.sidebar-divider { height: 1px; background: linear-gradient(90deg, transparent, rgba(184, 144, 60, 0.3), transparent); }

/* Menu Items */
.admin-nav-custom .nav-link-custom {
  color: #a0a0a0;
  text-decoration: none;
  padding: 14px 20px;
  border-radius: 12px;
  display: flex; align-items: center;
  margin-bottom: 8px;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  font-family: 'Montserrat', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
}

.icon-box {
  width: 32px;
  font-size: 1.1rem;
  transition: 0.3s;
}

.admin-nav-custom .nav-link-custom:hover {
  background: rgba(184, 144, 60, 0.05);
  color: #d4af37;
  transform: translateX(5px);
}

.admin-nav-custom .nav-link-custom.active {
  background: linear-gradient(90deg, rgba(184, 144, 60, 0.15), transparent);
  color: #d4af37;
  font-weight: 700;
  box-shadow: inset 4px 0 0 #d4af37;
}

.admin-nav-custom .nav-link-custom.active .icon-box {
  color: #fbf5b7;
  filter: drop-shadow(0 0 5px rgba(212, 175, 55, 0.5));
}

/* Link Xem Website */
.exit-link {
  border: 1px solid rgba(184, 144, 60, 0.2);
  background: rgba(255, 255, 255, 0.02);
}
.exit-link:hover {
  background: #d4af37 !important;
  color: #000 !important;
}

/* Trang trí */
.sidebar-ornament {
  position: absolute;
  bottom: 20px; right: 20px;
  font-size: 60px;
  color: rgba(184, 144, 60, 0.03);
  pointer-events: none;
}

/* ==========================================
   GIỮ NGUYÊN PHẦN STYLE NAVBAR KHÁCH HÀNG
========================================== */
.montserrat-font { font-family: 'Montserrat', sans-serif; }
.serif-font { font-family: 'Playfair Display', serif; } 
.royal-font { font-family: 'Cinzel', serif; }
.gold-text { color: #b8903c !important; }
.gold-text-bright { color: #b8903c !important; }
.letter-spacing-1 { letter-spacing: 1px; }
.letter-spacing-2 { letter-spacing: 2.5px; }

.navbar-royal-marble { 
  background-color: #faf9f6; 
  background-image: linear-gradient(rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0.8)), url('https://www.transparenttextures.com/patterns/white-marble.png'); 
  backdrop-filter: blur(5px); border-bottom: 1px solid rgba(184, 144, 60, 0.2); 
}

@media (min-width: 992px) {
    .header-left { flex: 1; display: flex; justify-content: flex-start; }
    .header-center { flex: 2; display: flex; justify-content: center; } 
    .header-right { flex: 1; display: flex; justify-content: flex-end; }
}

.logo-wrapper { display: flex; flex-direction: column; align-items: center; justify-content: center; line-height: 1; }
.gold-crown-icon { font-size: 1.6rem; color: #b8903c; margin-bottom: -2px; }
.gold-text-brand { font-size: 1.6rem; font-weight: 800; background: linear-gradient(to right, #8a6a24, #cba04b, #8a6a24); -webkit-background-clip: text; -webkit-text-fill-color: transparent; white-space: nowrap; }
.sub-text-watch { font-size: 0.65rem; letter-spacing: 12px; color: #8a6a24; font-weight: 600; margin-top: 4px; margin-left: 12px; }

.nav-link-royal { font-family: 'Montserrat', sans-serif; font-size: 13px; font-weight: 700; text-transform: uppercase; letter-spacing: 1px; color: #111 !important; padding: 10px 22px !important; transition: all 0.3s ease; position: relative; white-space: nowrap; }
.active-box { color: #b8903c !important; }
.active-box::before { content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0; background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='100%25' height='100%25'%3E%3Crect x='6' y='6' width='calc(100%25 - 12px)' height='calc(100%25 - 12px)' fill='none' stroke='%23b8903c' stroke-width='1.5'/%3E%3Ccircle cx='6' cy='6' r='4' fill='none' stroke='%23b8903c' stroke-width='1.5'/%3E%3Ccircle cx='calc(100%25 - 6px)' cy='6' r='4' fill='none' stroke='%23b8903c' stroke-width='1.5'/%3E%3Ccircle cx='6' cy='calc(100%25 - 6px)' r='4' fill='none' stroke='%23b8903c' stroke-width='1.5'/%3E%3Ccircle cx='calc(100%25 - 6px)' cy='calc(100%25 - 6px)' r='4' fill='none' stroke='%23b8903c' stroke-width='1.5'/%3E%3Ccircle cx='6' cy='6' r='1.5' fill='%23b8903c'/%3E%3Ccircle cx='calc(100%25 - 6px)' cy='6' r='1.5' fill='%23b8903c'/%3E%3Ccircle cx='6' cy='calc(100%25 - 6px)' r='1.5' fill='%23b8903c'/%3E%3Ccircle cx='calc(100%25 - 6px)' cy='calc(100%25 - 6px)' r='1.5' fill='%23b8903c'/%3E%3C/svg%3E"); background-size: 100% 100%; pointer-events: none; }

.action-icon-royal { color: #111; text-decoration: none; transition: transform 0.2s ease; display: flex; align-items: center; justify-content: center; cursor: pointer; }
.action-icon-royal:hover { transform: scale(1.05); color: #b8903c; }
.thin-icon { font-size: 1.3rem; -webkit-text-stroke: 0.3px; }

.custom-crest-wrapper { position: relative; width: 28px; height: 28px; display: flex; justify-content: center; align-items: center; }
.crest-bg { position: absolute; width: 100%; height: 100%; background: conic-gradient(from 45deg, #b8903c, #f3e5ab, #8b6914, #b8903c); border-radius: 4px; transform: rotate(45deg); opacity: 0.6; }
.crest-inner-icon { font-size: 1.2rem; color: #8b6914; z-index: 2; filter: drop-shadow(0 1px 1px rgba(255,255,255,0.5)); }

.wax-seal-container { position: relative; width: 32px; height: 32px; background: radial-gradient(circle at 30% 30%, #d4af37, #8b6914); border-radius: 50%; display: flex; justify-content: center; align-items: center; box-shadow: 0 2px 4px rgba(0,0,0,0.3); }
.wax-seal-border { position: absolute; width: 85%; height: 85%; border-radius: 50%; border: 1px dashed rgba(255,255,255,0.5); }
.wax-seal-icon { font-size: 1.1rem; color: #fff; z-index: 2; filter: drop-shadow(0 1px 1px rgba(0,0,0,0.5)); }

.cart-badge-royal { position: absolute; top: -2px; right: -6px; background-color: #b8903c; color: #fff; font-size: 9px; font-weight: 800; width: 15px; height: 15px; border-radius: 50%; display: flex; align-items: center; justify-content: center; }
.auth-link { font-family: 'Montserrat', sans-serif; color: #111; font-weight: 700; transition: color 0.3s; white-space: nowrap;}
.dropdown-menu-royal { border: 1px solid rgba(184, 144, 60, 0.2); border-radius: 0; box-shadow: 0 10px 30px rgba(0,0,0,0.1); margin-top: 25px !important; padding: 10px 0; min-width: 220px; background: #fff; }
.dropdown-menu-royal .dropdown-item { font-family: 'Montserrat', sans-serif; font-size: 13px; padding: 10px 20px; font-weight: 500; color: #333; }
.dropdown-menu-royal .dropdown-item:hover { background: #fdfaf0; color: #b8903c; }

@media (max-width: 991px) {
    .header-left { justify-content: center; width: 100%; margin-bottom: 10px; }
    .header-right { justify-content: center; width: 100%; margin-top: 15px;}
    .nav-link-royal { text-align: center; margin: 5px 0;}
}
</style>