<template>
  <footer class="watchshop-footer mt-5" id="footer-contact">
    
    <div class="royal-top-divider"></div>

    <div class="newsletter-section py-4">
      <div class="container">
      </div>
    </div>

    <div class="main-footer py-5">
      <div class="container">
        <div class="row g-4">
          
          <div class="col-lg-3 col-md-6 pe-lg-4">
            <router-link class="brand-text text-decoration-none d-inline-block mb-2" to="/">
              GOLDEN <span class="gold-text">EMPIRE</span>
            </router-link>
            <p class="letter-spacing-2 small gold-text opacity-75 mb-3" style="font-size: 10px;">ROYAL WATCH COLLECTOR</p>
            <p class="text-muted-royal small mb-4 text-justify" style="line-height: 1.8;">
              Biểu tượng của sự đẳng cấp và trường tồn. Chúng tôi mang đến những cỗ máy thời gian xa xỉ nhất, tôn vinh vị thế và phong cách doanh nhân của bạn.
            </p>
            <h6 class="gold-text text-uppercase fw-bold mb-3 small" style="letter-spacing: 2px;">Kết nối đế chế</h6>
            <div class="social-links d-flex gap-2">
              <a href="#" class="social-icon"><i class="bi bi-facebook"></i></a>
              <a href="#" class="social-icon"><i class="bi bi-instagram"></i></a>
              <a href="#" class="social-icon"><i class="bi bi-youtube"></i></a>
              <a href="#" class="social-icon"><i class="bi bi-tiktok"></i></a>
            </div>
          </div>

          <div class="col-lg-2 col-md-3 col-6">
            <h6 class="footer-title">VỀ CHÚNG TÔI</h6>
            <ul class="list-unstyled footer-links mt-3">
              <li><router-link to="/">Trang chủ</router-link></li>
              <li><router-link to="/products">Bộ sưu tập</router-link></li>
              <li><a href="#">Lịch sử thương hiệu</a></li>
              <li><a href="#">Tạp chí đồng hồ</a></li>
              <li><a href="#">Hệ thống Showroom</a></li>
            </ul>
          </div>

          <div class="col-lg-3 col-md-3 col-6">
            <h6 class="footer-title">ĐẶC QUYỀN KHÁCH HÀNG</h6>
            <ul class="list-unstyled footer-links mt-3">
              <li><a href="#">Bảo hành quốc tế 5 năm</a></li>
              <li><a href="#">Thẩm định thật giả</a></li>
              <li><a href="#">Bảo mật thông tin VIP</a></li>
              <li><a href="#">Bảo dưỡng định kỳ</a></li>
              <li><a href="#">Giao hàng hỏa tốc</a></li>
            </ul>
          </div>

          <div class="col-lg-4 col-md-12">
            <h6 class="footer-title mb-3">SHOWROOM CHÍNH TÂM</h6>
            <ul class="list-unstyled contact-info mb-3">
              <li class="d-flex mb-2">
                <i class="bi bi-geo-alt-fill gold-text me-3 mt-1 fs-5"></i> 
                <span class="text-muted-royal small">170A Thanh Niên, Quang Trung,<br>TP. Quy Nhơn, Bình Định</span>
              </li>
              <li class="d-flex mb-2">
                <i class="bi bi-telephone-fill gold-text me-3 mt-1 fs-5"></i> 
                <span class="text-muted-royal small">Hotline VIP: <strong class="gold-text-static">0999.888.777</strong></span>
              </li>
              <li class="d-flex mb-3">
                <i class="bi bi-envelope-fill gold-text me-3 mt-1 fs-5"></i> 
                <span class="text-muted-royal small">concierge@goldenempire.vn</span>
              </li>
            </ul>
            
            <div class="map-container rounded-1 overflow-hidden border-gold-royal mt-3 shadow-lg">
               <iframe 
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3875.283153066901!2d109.2074278748561!3d13.761790586631111!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x316f6da2764baa65%3A0xc43c8fee02505f3d!2zVHLGsOG7nW5nIENhbyDEkeG6s25nIEZQVCBQb2x5dGVjaG5pYw!5e0!3m2!1sen!2s!4v1774546507419!5m2!1sen!2s"
                width="100%" 
                height="150" 
                style="border:0;" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
            </div>
          </div>

        </div>
      </div>
    </div>
    
    <div class="bottom-footer py-3 border-top-gold-royal">
      <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
        <span class="small text-muted-royal mb-2 mb-md-0">
          © 2026 <strong class="gold-text-static">GOLDEN EMPIRE</strong> Exclusive. Crafted by <strong class="text-light">Group Java6</strong>
        </span>
        <div class="payment-methods">
          <i class="bi bi-cc-visa mx-2 fs-4 text-muted-royal hover-gold" title="Visa"></i>
          <i class="bi bi-cc-mastercard mx-2 fs-4 text-muted-royal hover-gold" title="MasterCard"></i>
          <img src="https://pay.payos.vn/assets/img/logo-payos.png" alt="PayOS" class="pay-logo-small mx-2">
          <i class="bi bi-shield-lock-fill mx-2 fs-4 gold-text-static" title="100% Secure"></i>
        </div>
      </div>
    </div>

    <div class="bg-ornament">⚜</div>
  </footer>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@700;800&family=Playfair+Display:ital,wght@0,700;1,700&display=swap');

/* TỔNG THỂ: GỖ MUN HUYỀN BÍ */
.watchshop-footer {
  background-color: #0c0a07; /* Màu đen nâu sâu thẳm */
  color: #d1d1d1;
  font-family: 'Montserrat', sans-serif;
  position: relative;
  overflow: hidden;
}

.royal-top-divider {
  height: 3px;
  background: linear-gradient(to right, transparent, #D4AF37, #FBF5B7, #D4AF37, transparent);
}

/* CHỮ VÀNG GOLD KIM LOẠI */
.gold-text {
  background: linear-gradient(to bottom, #fbf5b7 0%, #d4af37 50%, #aa771c 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent !important;
  display: inline-block;
  filter: drop-shadow(0 2px 2px rgba(0,0,0,0.5));
}

.gold-text-static {
  color: #D4AF37 !important;
}

/* LOGO */
.brand-text {
  font-family: 'Playfair Display', serif;
  font-weight: 900; 
  font-size: 1.8rem;
  color: #ffffff; 
  letter-spacing: 2px;
}

.letter-spacing-2 { letter-spacing: 2.5px; }

/* TIÊU ĐỀ CỘT */
.footer-title {
  color: #ffffff;
  font-weight: 700;
  font-size: 0.9rem;
  letter-spacing: 2px;
  position: relative;
  padding-bottom: 12px;
}
.footer-title::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  width: 40px;
  height: 2px;
  background: #D4AF37;
}

/* LINKS */
.text-muted-royal { color: #a0a0a0; }

.footer-links li { margin-bottom: 12px; }
.footer-links a { 
  text-decoration: none; 
  color: #a0a0a0; 
  font-size: 0.85rem; 
  transition: all 0.4s ease; 
}
.footer-links a:hover { 
  color: #FBF5B7; 
  padding-left: 8px;
  text-shadow: 0 0 8px rgba(212, 175, 55, 0.5);
}

/* SOCIAL ICONS */
.social-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border: 1px solid rgba(212, 175, 55, 0.3); 
  color: #D4AF37; 
  background-color: rgba(255,255,255,0.03);
  border-radius: 2px;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.social-icon:hover {
  background: #D4AF37;
  color: #0c0a07;
  transform: translateY(-5px) rotate(8deg);
  box-shadow: 0 5px 15px rgba(212, 175, 55, 0.4);
}

/* MAP & BORDER */
.border-gold-royal {
  border: 1px solid #3d3423;
}
.map-container iframe {
  filter: invert(90%) hue-rotate(180deg) brightness(95%) contrast(90%); /* Map chế độ Dark sang trọng */
}

.border-top-gold-royal {
  border-top: 1px solid rgba(212, 175, 55, 0.15);
}

.bottom-footer {
  background-color: #080705;
}

.pay-logo-small {
  height: 20px;
  background: white;
  padding: 2px;
  border-radius: 2px;
  filter: grayscale(100%);
  transition: 0.3s;
}
.pay-logo-small:hover { filter: grayscale(0%); }

.hover-gold:hover {
  color: #FBF5B7 !important;
}

/* HỌA TIẾT ẨN */
.bg-ornament {
  position: absolute;
  right: -20px;
  bottom: -20px;
  font-size: 150px;
  color: rgba(212, 175, 55, 0.03);
  pointer-events: none;
  transform: rotate(-15deg);
}

.text-justify { text-align: justify; }
</style>