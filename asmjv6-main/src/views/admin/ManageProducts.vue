<template>
  <div class="admin-products-page p-4 p-md-5 custom-scrollbar animate__animated animate__fadeIn">
    
    <div class="d-flex justify-content-between align-items-center mb-5 flex-wrap gap-4 border-bottom-gold pb-4">
      <div class="d-flex align-items-center">
        <div class="royal-logo-circle me-3 shadow-sm d-flex align-items-center justify-content-center">
          <i class="bi bi-crown-fill gold-text fs-4"></i>
        </div>
        <div>
          <h2 class="luxury-title mb-0">QUẢN LÝ <span class="gold-text-gradient">TUYỆT TÁC</span></h2>
          <p class="text-muted small mb-0 fw-bold letter-spacing-2 system-font mt-1" style="font-size: 11px;">HỆ THỐNG ĐIỀU HÀNH GOLDEN EMPIRE</p>
        </div>
      </div>
      
      <div class="d-flex gap-3 align-items-center flex-grow-1 justify-content-md-end flex-wrap">
        <div class="position-relative search-royal-wrapper">
          <i class="bi bi-search position-absolute top-50 start-0 translate-middle-y ms-3 gold-text"></i>
          <input type="text" v-model="searchQuery" class="form-control search-royal rounded-pill ps-5 system-font" placeholder="Tìm tên, mã Ref, thương hiệu...">
        </div>

        <button class="btn btn-royal-gold rounded-pill fw-bold shadow-sm px-4 py-2 text-uppercase letter-spacing-1 d-flex align-items-center system-font" @click="openAddModal">
          <i class="bi bi-plus-lg me-2"></i> THÊM MỚI
        </button>
      </div>
    </div>

    <div class="products-area">
      <div v-if="isLoading" class="text-center py-5">
        <div class="spinner-royal mb-3"></div>
        <p class="gold-text fw-bold small text-uppercase letter-spacing-1 system-font">Đang tải dữ liệu kho...</p>
      </div>

      <div class="table-responsive px-2 pb-3" v-else>
        <table class="table luxury-card-table align-middle">
          <thead>
            <tr>
              <th class="ps-4">SẢN PHẨM</th>
              <th>THÔNG SỐ</th>
              <th>GIÁ BÁN</th>
              <th>TRẠNG THÁI</th>
              <th class="text-end pe-4">HÀNH ĐỘNG</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="p in filteredProducts" :key="p.id" class="product-row animate__animated animate__fadeInUp">
              
              <td class="ps-4 py-3">
                <div class="d-flex align-items-center">
                  <div class="product-frame me-3 shadow-sm">
                    <img :src="getImageUrl(p.imageUrl)" class="img-fluid" alt="img" @error="handleImageError">
                    <div class="id-badge shadow-sm">ID: {{ p.id }}</div>
                  </div>
                  <div>
                    <h6 class="fw-bold mb-1 text-dark system-font fs-6 title-hover" style="line-height: 1.4;">{{ p.name }}</h6>
                    <span class="ref-tag system-font">Ref: {{ p.code || '---' }}</span>
                  </div>
                </div>
              </td>
              
              <td class="py-3">
                <div class="d-flex flex-column small system-font">
                  <span class="badge-category rounded-pill mb-2 align-self-start">{{ p.categoryName || 'Chưa phân loại' }}</span>
                  <span class="text-muted text-uppercase letter-spacing-1" style="font-size: 11px;">Thương hiệu: <strong class="gold-text">{{ p.brand }}</strong></span>
                </div>
              </td>
              
              <td class="py-3 system-font">
                <div v-if="isSaleActive(p)">
                  <div class="text-danger fw-bolder fs-5">{{ formatPrice(calculateSalePrice(p.price, p.discount)) }}</div>
                  <div class="d-flex align-items-center mt-1">
                    <small class="text-muted text-decoration-line-through me-2 fw-medium">{{ formatPrice(p.price) }}</small>
                    <span class="sale-tag">-{{ p.discount }}%</span>
                  </div>
                </div>
                <div v-else class="fw-bolder text-dark fs-5">
                  {{ formatPrice(p.price) }}
                </div>
              </td>
              
              <td class="py-3">
                <span v-if="p.stock > 0" class="status-pill bg-success-light system-font">
                  <i class="bi bi-check2-circle"></i> Sẵn sàng ({{ p.stock }})
                </span>
                <span v-else class="status-pill bg-danger-light system-font">
                  <i class="bi bi-x-circle"></i> Hết hàng
                </span>
              </td>
              
              <td class="text-end pe-4 py-3">
                <div class="d-flex justify-content-end gap-2 action-btns">
                  <button class="btn-r btn-r-sale shadow-sm" @click="openSaleModal(p)" title="Khuyến mãi"><i class="bi bi-percent"></i></button>
                  <button class="btn-r btn-r-import shadow-sm" @click="openImportModal(p)" title="Nhập kho"><i class="bi bi-box-seam"></i></button>
                  <button class="btn-r btn-r-edit shadow-sm" @click="openEditModal(p)" title="Chỉnh sửa"><i class="bi bi-pencil-square"></i></button>
                  <button class="btn-r btn-r-delete shadow-sm" @click="deleteProduct(p.id)" title="Xóa"><i class="bi bi-trash"></i></button>
                </div>
              </td>
              
            </tr>
            
            <tr v-if="filteredProducts.length === 0">
              <td colspan="5" class="text-center py-5">
                <div class="py-5 d-flex flex-column align-items-center bg-white rounded-4 border shadow-sm">
                  <i class="bi bi-inboxes gold-text mb-3" style="font-size: 3rem; opacity: 0.5;"></i>
                  <p class="text-muted fst-italic mb-0 system-font">
                    <span v-if="products.length === 0">Hệ thống chưa có sản phẩm nào.</span>
                    <span v-else>Không tìm thấy sản phẩm nào phù hợp với "<strong class="text-dark">{{ searchQuery }}</strong>".</span>
                  </p>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <div class="modal fade luxury-modal" id="productModal" tabindex="-1" aria-hidden="true" ref="productModalRef">
      <div class="modal-dialog modal-xl modal-dialog-centered">
        <div class="modal-content royal-modal-white shadow-lg">
          
          <div class="modal-header border-bottom-gold bg-fdf px-4 py-3">
            <h5 class="modal-title luxury-title fw-bold text-uppercase letter-spacing-1 text-dark">
              <i class="bi" :class="isEditing ? 'bi-pencil-square gold-text me-2' : 'bi-plus-circle gold-text me-2'"></i>
              {{ isEditing ? 'Cập nhật tuyệt tác' : 'Thêm mới tuyệt tác' }}
            </h5>
            <button type="button" class="btn-close shadow-none" data-bs-dismiss="modal"></button>
          </div>
          
          <div class="modal-body p-0 system-font">
            <form @submit.prevent="saveProduct">
              <div class="row g-0">
                
                <div class="col-lg-5 p-4 p-md-5 bg-marble-light border-end">
                  <h6 class="gold-text fw-bold mb-3 text-uppercase letter-spacing-1">Hình ảnh đại diện</h6>
                  <input type="file" ref="fileInput" class="d-none" accept="image/*" @change="previewImage">
                  <div class="upload-royal-box shadow-sm mb-4" @click="fileInput.click()">
                    <template v-if="previewImgUrl">
                      <img :src="previewImgUrl" class="img-preview rounded">
                      <button type="button" @click.stop="removeMainImage" class="btn-remove-p shadow"><i class="bi bi-x-lg"></i></button>
                    </template>
                    <div v-else class="hint-text">
                      <i class="bi bi-cloud-arrow-up fs-1 d-block mb-2"></i>
                      <span class="small fw-bold letter-spacing-1">TẢI ẢNH LÊN</span>
                    </div>
                  </div>

                  <h6 class="gold-text fw-bold mb-3 text-uppercase letter-spacing-1 mt-2">Thư viện ảnh chi tiết</h6>
                  <div class="album-grid-royal">
                    <div v-for="(url, index) in albumPreviews" :key="index" class="album-p-item shadow-sm">
                      <img :src="url">
                      <button type="button" @click="removeAlbumImage(index)" class="btn-mini-x shadow"><i class="bi bi-x-lg"></i></button>
                    </div>
                    <label class="album-p-add shadow-sm">
                      <input type="file" class="d-none" multiple accept="image/*" @change="handleAlbumChange">
                      <i class="bi bi-plus-lg fs-4"></i>
                    </label>
                  </div>
                </div>

                <div class="col-lg-7 p-4 p-md-5 bg-white">
                  <div class="row g-4">
                    <div class="col-12">
                      <label class="r-label">Tên sản phẩm</label>
                      <input type="text" v-model="form.name" class="r-input" placeholder="Nhập tên..." required>
                    </div>
                    <div class="col-md-6">
                      <label class="r-label">Danh mục</label>
                      <select v-model="form.categoryId" class="r-input">
                        <option value="">-- Phân loại --</option>
                        <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.name }}</option>
                      </select>
                    </div>
                    <div class="col-md-6">
                      <label class="r-label">Giá niêm yết (VNĐ)</label>
                      <input type="number" v-model="form.price" class="r-input fw-bold text-danger bg-danger-subtle border-danger-subtle" placeholder="0" required>
                    </div>
                    <div class="col-12">
                      <label class="r-label">Câu chuyện thiết kế</label>
                      <textarea v-model="form.description" class="r-input" rows="3" placeholder="Mô tả sự tinh xảo..."></textarea>
                    </div>
                    
                    <div class="col-12 my-2"><hr class="border-gold-subtle opacity-50"></div>

                    <div class="col-md-6">
                      <label class="r-label">Thương hiệu</label>
                      <input type="text" v-model="form.brand" class="r-input" placeholder="VD: Rolex, Patek Philippe...">
                    </div>
                    <div class="col-md-6">
                      <label class="r-label">Mã định danh (Ref)</label>
                      <input type="text" v-model="form.code" class="r-input" placeholder="VD: 116610LN">
                    </div>
                    <div class="col-md-6">
                      <label class="r-label">Động cơ (Máy)</label>
                      <input type="text" v-model="form.machineType" class="r-input" placeholder="VD: Automatic Calibre 3135">
                    </div>
                    <div class="col-md-6">
                      <label class="r-label">Chất liệu kính</label>
                      <input type="text" v-model="form.glassMaterial" class="r-input" placeholder="VD: Sapphire nguyên khối">
                    </div>
                    <div class="col-md-6">
                      <label class="r-label">Đường kính mặt</label>
                      <input type="text" v-model="form.diameter" class="r-input" placeholder="VD: 40mm">
                    </div>
                    <div class="col-md-6">
                      <label class="r-label">Khả năng kháng nước</label>
                      <input type="text" v-model="form.waterResistance" class="r-input" placeholder="VD: 300m / 1000ft">
                    </div>
                  </div>
                  
                  <div class="mt-5 pt-3 d-flex justify-content-end align-items-center">
                    <button type="button" class="btn btn-light border rounded-pill px-4 py-2 me-3 fw-bold text-uppercase letter-spacing-1 text-muted" data-bs-dismiss="modal">Hủy bỏ</button>
                    <button type="submit" class="btn btn-royal-gold rounded-pill fw-bold py-2 px-5 text-uppercase letter-spacing-1 shadow" :disabled="isSaving">
                      <span v-if="isSaving" class="spinner-border spinner-border-sm me-2"></span>
                      <i v-else class="bi bi-check-circle-fill me-2"></i> Lưu hồ sơ
                    </button>
                  </div>
                </div>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade luxury-modal" id="importModal" tabindex="-1" aria-hidden="true" ref="importModalRef">
      <div class="modal-dialog modal-dialog-centered" style="max-width: 400px;">
        <div class="modal-content royal-modal-white shadow-lg">
          <div class="modal-header border-bottom-gold bg-fdf px-4 py-3">
            <h6 class="modal-title fw-bold text-dark text-uppercase letter-spacing-1 system-font"><i class="bi bi-box-arrow-in-down gold-text me-2"></i>Nhập kho sản phẩm</h6>
            <button type="button" class="btn-close shadow-none" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body p-4 p-md-5 bg-white system-font">
            <form @submit.prevent="submitImport">
              <div class="mb-4 text-center border-bottom border-dashed pb-3">
                <p class="small text-muted text-uppercase letter-spacing-1 mb-1">Tuyệt tác:</p>
                <h6 class="fw-bold text-dark fs-5">{{ currentImportProduct.name }}</h6>
              </div>
              <div class="mb-4">
                <label class="form-label small fw-bold text-muted text-uppercase letter-spacing-1 text-center d-block">Số lượng bổ sung</label>
                <input type="number" v-model="importQuantity" class="form-control form-control-lg text-center fw-bold r-input text-gold bg-light" min="1" required style="font-size: 28px;">
              </div>
              <div class="d-grid">
                <button type="submit" class="btn btn-dark rounded-pill fw-bold py-3 text-uppercase letter-spacing-1 shadow-sm" :disabled="isSaving">
                  <span v-if="isSaving" class="spinner-border spinner-border-sm me-2"></span> Xác nhận nhập
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade luxury-modal" id="saleModal" tabindex="-1" aria-hidden="true" ref="saleModalRef">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content royal-modal-white shadow-lg">
          <div class="modal-header border-bottom-gold bg-fdf px-4 py-3">
            <h6 class="modal-title fw-bold text-dark text-uppercase letter-spacing-1 system-font"><i class="bi bi-stars text-danger me-2"></i>Thiết lập đặc quyền</h6>
            <button type="button" class="btn-close shadow-none" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body p-4 p-md-5 bg-white system-font">
            <form @submit.prevent="submitSale">
              <div class="mb-4 text-center border-bottom border-dashed pb-3">
                <p class="small text-muted text-uppercase letter-spacing-1 mb-1">Sản phẩm áp dụng:</p>
                <h6 class="fw-bold text-dark fs-5">{{ currentSaleProduct.name }}</h6>
              </div>
              
              <div class="mb-4">
                <label class="r-label text-center d-block">Tỷ lệ chiết khấu (%)</label>
                <div class="input-group">
                  <input type="number" v-model="saleForm.discount" class="form-control r-input fw-bold text-danger fs-5 text-center" min="0" max="100" required>
                  <span class="input-group-text bg-danger text-white border-danger"><i class="bi bi-percent"></i></span>
                </div>
              </div>
              
              <div class="row g-3 mb-4">
                <div class="col-md-6">
                  <label class="r-label">Kích hoạt từ</label>
                  <input type="datetime-local" step="1" v-model="saleForm.discountStart" class="r-input" required>
                </div>
                <div class="col-md-6">
                  <label class="r-label">Kết thúc vào</label>
                  <input type="datetime-local" step="1" v-model="saleForm.discountEnd" class="r-input" required>
                </div>
              </div>
              
              <div class="p-4 bg-marble-light border border-gold-subtle rounded-3 mb-4 text-center shadow-sm">
                <div class="text-muted small text-uppercase letter-spacing-1 mb-1">Giá niêm yết: <span class="text-decoration-line-through">{{ formatPrice(currentSaleProduct.price) }}</span></div>
                <div class="fw-bolder text-dark text-uppercase letter-spacing-1 mt-2">Giá đặc quyền: <strong class="text-danger fs-3 d-block mt-1">{{ formatPrice(calculateSalePrice(currentSaleProduct.price, saleForm.discount)) }}</strong></div>
              </div>
              
              <div class="d-grid">
                <button type="submit" class="btn btn-royal-gold rounded-pill fw-bold py-3 text-uppercase letter-spacing-1 shadow-sm" :disabled="isSaving">
                  <span v-if="isSaving" class="spinner-border spinner-border-sm me-2"></span> Ban hành chính sách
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
// GIỮ NGUYÊN 100% SCRIPT CỦA BẠN, KHÔNG SỬA ĐỔI BẤT KỲ LOGIC NÀO
import { ref, onMounted, computed } from 'vue';
import api from '@/api/index';
// @ts-ignore
import { Modal } from 'bootstrap';

const products = ref<any[]>([]);
const categories = ref<any[]>([]);
const isLoading = ref(true);
const isSaving = ref(false);

const searchQuery = ref('');

const filteredProducts = computed(() => {
  if (!searchQuery.value) return products.value;
  const query = searchQuery.value.toLowerCase();
  return products.value.filter(p => 
    (p.name && p.name.toLowerCase().includes(query)) || 
    (p.code && p.code.toLowerCase().includes(query)) ||
    (p.brand && p.brand.toLowerCase().includes(query))
  );
});

const productModalRef = ref(null);
const importModalRef = ref(null);
const saleModalRef = ref(null);

let productModalInstance: any = null;
let importModalInstance: any = null;
let saleModalInstance: any = null;

const isEditing = ref(false);
const previewImgUrl = ref('');
const fileInput = ref<any>(null);
const albumPreviews = ref<string[]>([]);

const form = ref({
  id: '',
  name: '',
  price: '',
  brand: '',
  categoryId: '',
  description: '',
  code: '',
  machineType: '',
  glassMaterial: '',
  diameter: '',
  waterResistance: '',
  imageFile: null as File | null,
  albumFiles: [] as File[]
});

const currentImportProduct = ref({ id: '', name: '' });
const importQuantity = ref(1);

const currentSaleProduct = ref<any>({});
const saleForm = ref({
  discount: 0,
  discountStart: '',
  discountEnd: ''
});

const fetchData = async () => {
  isLoading.value = true;
  try {
    const [prodRes, catRes] = await Promise.all([
      api.get('/admin/products'),
      api.get('/admin/categories')
    ]);
    products.value = prodRes.data;
    categories.value = catRes.data;
  } catch (error) {
    console.error("Lỗi fetch data:", error);
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchData();
  if (productModalRef.value) productModalInstance = new Modal(productModalRef.value);
  if (importModalRef.value) importModalInstance = new Modal(importModalRef.value);
  if (saleModalRef.value) saleModalInstance = new Modal(saleModalRef.value);
});

const getImageUrl = (img: string) => {
  if (!img || img === 'null') return 'https://via.placeholder.com/50';
  if (img.startsWith('http')) return img;
  return `http://localhost:8080/images/${img}`; 
};

const handleImageError = (e: any) => {
  e.target.src = 'https://via.placeholder.com/50';
};

const formatPrice = (val: number) => {
  if (!val) return '0 ₫';
  return new Intl.NumberFormat('vi-VN').format(val) + ' ₫';
};

const previewImage = (e: any) => {
  const file = e.target.files[0];
  if (file) {
    form.value.imageFile = file;
    previewImgUrl.value = URL.createObjectURL(file);
  }
};

const resetForm = () => {
  form.value = {
    id: '', name: '', price: '', brand: '', categoryId: '', description: '',
    code: '', machineType: '', glassMaterial: '', diameter: '', waterResistance: '', 
    imageFile: null, albumFiles: []
  };
  previewImgUrl.value = '';
  albumPreviews.value = []; 
  if (fileInput.value) fileInput.value.value = '';
};

const openAddModal = () => {
  isEditing.value = false;
  resetForm();
  productModalInstance?.show();
};

const openEditModal = (p: any) => {
  isEditing.value = true;
  form.value = {
    id: p.id, name: p.name, price: p.price, brand: p.brand || '', categoryId: p.categoryId || '',
    description: p.description || '', code: p.code || '', machineType: p.machineType || '',
    glassMaterial: p.glassMaterial || '', diameter: p.diameter || '', waterResistance: p.waterResistance || '',
    imageFile: null, albumFiles: []
  };

  previewImgUrl.value = getImageUrl(p.imageUrl);
  albumPreviews.value = []; 
  if (p.imageUrls && p.imageUrls.length > 0) {
    if (Array.isArray(p.imageUrls)) {
      albumPreviews.value = p.imageUrls.map((img: string) => getImageUrl(img));
    } else if (typeof p.imageUrls === 'string') {
      albumPreviews.value = p.imageUrls.split(',').map((img: string) => getImageUrl(img));
    }
  }
  productModalInstance?.show();
};

const saveProduct = async () => {
  isSaving.value = true;
  try {
    const formData = new FormData();
    if (form.value.id) formData.append('id', form.value.id);
    formData.append('name', form.value.name);
    formData.append('price', form.value.price);
    formData.append('brand', form.value.brand);
    formData.append('description', form.value.description);
    formData.append('code', form.value.code);
    formData.append('machineType', form.value.machineType);
    formData.append('glassMaterial', form.value.glassMaterial);
    formData.append('diameter', form.value.diameter);
    formData.append('waterResistance', form.value.waterResistance);
    
    if (form.value.categoryId) formData.append('category.id', form.value.categoryId);
    if (form.value.imageFile) formData.append('imageFile', form.value.imageFile);

    if (form.value.albumFiles.length > 0) {
      form.value.albumFiles.forEach(file => {
        formData.append('albumFiles', file); 
      });
    }

    await api.post('/admin/products', formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    });

    productModalInstance?.hide();
    fetchData(); 
  } catch (error) {
    alert("Lỗi khi lưu sản phẩm!");
  } finally {
    isSaving.value = false;
  }
};

const removeMainImage = () => {
  form.value.imageFile = null;
  previewImgUrl.value = '';
  if (fileInput.value) fileInput.value.value = ''; 
};

const handleAlbumChange = (e: any) => {
  const files = Array.from(e.target.files) as File[];
  files.forEach(f => {
    form.value.albumFiles.push(f);
    albumPreviews.value.push(URL.createObjectURL(f));
  });
};

const removeAlbumImage = (index: number) => {
  form.value.albumFiles.splice(index, 1);
  albumPreviews.value.splice(index, 1);
};

const deleteProduct = async (id: number) => {
  if (confirm('Cảnh báo: Hành động này sẽ xóa vĩnh viễn sản phẩm khỏi hệ thống. Xác nhận xóa?')) {
    try {
      await api.delete(`/admin/products/${id}`);
      fetchData();
    } catch (error) {
      alert("Không thể xóa tuyệt tác này (đã phát sinh giao dịch).");
    }
  }
};

const openImportModal = (p: any) => {
  currentImportProduct.value = { id: p.id, name: p.name };
  importQuantity.value = 1;
  importModalInstance?.show();
};

const submitImport = async () => {
  isSaving.value = true;
  try {
    await api.post('/admin/products/import-stock', {
      id: currentImportProduct.value.id,
      quantity: importQuantity.value
    });
    importModalInstance?.hide();
    fetchData();
  } catch (error) {
    alert("Lỗi khi nhập kho!");
  } finally {
    isSaving.value = false;
  }
};

const calculateSalePrice = (price: any, discount: any) => {
  return price * (1 - (discount || 0) / 100);
};

const isSaleActive = (p: any) => {
  if (!p.discount || p.discount <= 0 || !p.discountStart || !p.discountEnd) return false;
  const parseJavaDate = (str: string) => {
    if (!str) return new Date(0);
    const [datePart, timePart] = str.split(' ');
    if (!datePart || !timePart) return new Date(0);
    const [d, m, y] = datePart.split('/');
    return new Date(`${y}-${m}-${d}T${timePart}`);
  };
  const now = new Date();
  const start = parseJavaDate(p.discountStart);
  const end = parseJavaDate(p.discountEnd);
  return now >= start && now <= end;
};

const openSaleModal = (p: any) => {
  currentSaleProduct.value = p;
  const formatInputDate = (javaDate: string) => {
    if (!javaDate) return '';
    const [datePart, timePart] = javaDate.split(' ');
    if (!datePart || !timePart) return '';
    const [d, m, y] = datePart.split('/');
    return `${y}-${m}-${d}T${timePart}`;
  };

  saleForm.value = {
    discount: p.discount || 0,
    discountStart: formatInputDate(p.discountStart),
    discountEnd: formatInputDate(p.discountEnd)
  };
  saleModalInstance?.show();
};

const submitSale = async () => {
  isSaving.value = true;
  try {
    const formData = new FormData();
    const p = currentSaleProduct.value;
    
    if (p.id != null) formData.append('id', p.id.toString());
    if (p.name) formData.append('name', p.name);
    if (p.price != null) formData.append('price', p.price.toString());
    if (p.brand && p.brand !== 'null') formData.append('brand', p.brand);
    if (p.description && p.description !== 'null') formData.append('description', p.description);
    if (p.code && p.code !== 'null') formData.append('code', p.code);
    if (p.machineType && p.machineType !== 'null') formData.append('machineType', p.machineType);
    if (p.glassMaterial && p.glassMaterial !== 'null') formData.append('glassMaterial', p.glassMaterial);
    if (p.diameter && p.diameter !== 'null') formData.append('diameter', p.diameter);
    if (p.waterResistance && p.waterResistance !== 'null') formData.append('waterResistance', p.waterResistance);
    if (p.categoryId && p.categoryId !== 'null') formData.append('category.id', p.categoryId.toString());

    formData.append('discount', saleForm.value.discount ? saleForm.value.discount.toString() : '0');
    
    const formatJavaDate = (inputDate: string) => {
      if (!inputDate) return ''; 
      const [datePart, timePart] = inputDate.split('T');
      if (!datePart || !timePart) return '';
      const [y, m, d] = datePart.split('-');
      let finalTime = timePart;
      if (finalTime.split(':').length === 2) finalTime += ':00'; 
      return `${d}/${m}/${y} ${finalTime}`;
    };

    const dStart = formatJavaDate(saleForm.value.discountStart);
    if (dStart) formData.append('discountStart', dStart);
    const dEnd = formatJavaDate(saleForm.value.discountEnd);
    if (dEnd) formData.append('discountEnd', dEnd);

    await api.post('/admin/products', formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    });

    saleModalInstance?.hide();
    fetchData();
  } catch (error) {
    console.error("Lỗi khi lưu khuyến mãi:", error);
    alert("Lỗi cấu trúc thời gian! Vui lòng kiểm tra lại định dạng.");
  } finally {
    isSaving.value = false;
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   WHITE ROYAL & GOLD THEME (BRIGHT & CLEAN)
========================================== */
.admin-products-page {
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
.text-gold { color: #B38728 !important; }
.border-bottom-gold { border-bottom: 2px solid rgba(179, 135, 40, 0.15); }
.border-gold-subtle { border-color: rgba(179, 135, 40, 0.2) !important; }
.border-dashed { border-bottom: 1px dashed #e0e0e0 !important; }
.letter-spacing-1 { letter-spacing: 1px; }
.letter-spacing-2 { letter-spacing: 2px; }

/* HEADER ICON */
.royal-logo-circle {
  width: 45px; height: 45px; border: 2px solid #D4AF37;
  border-radius: 50%; background: #fff;
}

/* SEARCH */
.search-royal-wrapper { width: 100%; max-width: 350px; }
.search-royal {
  background: #fff; border: 1px solid #e0e0e0; padding: 10px 20px;
  font-size: 13px; transition: 0.3s; box-shadow: 0 2px 5px rgba(0,0,0,0.02);
}
.search-royal:focus { border-color: #D4AF37; outline: none; box-shadow: 0 0 10px rgba(212, 175, 55, 0.15); }

/* BẢNG DỮ LIỆU - DẠNG THẺ (CARD-STYLE TABLE) */
.luxury-card-table { border-collapse: separate; border-spacing: 0 12px; margin-top: -12px; }
.luxury-card-table thead th { 
  font-family: 'Montserrat', sans-serif;
  font-size: 11px; color: #888; font-weight: 700; 
  padding: 0 15px 12px 15px; border: none; background: transparent;
}
.luxury-card-table tbody tr { background-color: #fff; transition: all 0.3s ease; border-radius: 12px; }
.product-row { box-shadow: 0 2px 8px rgba(0,0,0,0.03); }
.product-row:hover { transform: translateY(-4px); box-shadow: 0 10px 25px rgba(179, 135, 40, 0.1) !important; z-index: 1; position: relative; }
.luxury-card-table td { padding: 18px 15px; border-top: 1px solid transparent; border-bottom: 1px solid transparent; }
.luxury-card-table td:first-child { border-left: 3px solid transparent; border-top-left-radius: 12px; border-bottom-left-radius: 12px; }
.luxury-card-table tr:hover td:first-child { border-left-color: #D4AF37; }
.luxury-card-table td:last-child { border-right: 1px solid transparent; border-top-right-radius: 12px; border-bottom-right-radius: 12px; }

/* TRONG BẢNG */
.product-frame {
  width: 70px; height: 70px; background: #fdfdfd; border: 1px solid #eee;
  border-radius: 10px; display: flex; align-items: center; justify-content: center;
  position: relative; padding: 10px;
}
.product-frame img { max-height: 100%; object-fit: contain; mix-blend-mode: multiply; }

/* Sửa lại ID Badge cho đẹp hơn */
.id-badge {
  position: absolute; top: -8px; left: -8px; background: #D4AF37; color: #fff;
  font-size: 10px; padding: 3px 8px; border-radius: 6px; font-weight: 800;
}

.title-hover { transition: color 0.3s; }
.product-row:hover .title-hover { color: #B38728 !important; }
.ref-tag { font-size: 10px; background: #f8f8f8; padding: 3px 8px; border-radius: 4px; color: #888; font-weight: 600;}
.sale-tag { background: #fee2e2; color: #ef4444; font-size: 10px; font-weight: 800; padding: 1px 6px; border-radius: 4px; }
.badge-category { display: inline-block; background: #fdfbf7; color: #B38728; border: 1px solid #e8dcc4; font-size: 10px; text-transform: uppercase; letter-spacing: 1px; padding: 5px 10px; font-weight: bold; }

/* TRẠNG THÁI - FIX RỚT DÒNG TẠI ĐÂY */
.status-pill { 
  font-size: 11px; 
  font-weight: 700; 
  padding: 6px 16px; 
  border-radius: 50px; 
  display: inline-flex; 
  align-items: center;
  justify-content: center;
  gap: 6px;
  white-space: nowrap; /* Bắt buộc 1 dòng */
  letter-spacing: 0.5px;
}
.bg-success-light { background: #e6f7ed; color: #1e7e34; border: 1px solid #c3e6cb;}
.bg-danger-light { background: #feebeb; color: #dc3545; border: 1px solid #f5c6cb;}

/* NÚT THAO TÁC */
.btn-r {
  width: 36px; height: 36px; border-radius: 50%; border: 1px solid #eee;
  background: #fff; color: #666; transition: 0.3s; display: inline-flex; align-items: center; justify-content: center;
}
.btn-r:hover { transform: scale(1.1); color: #fff; border-color: transparent; }
.btn-r-sale:hover { background: #B38728; }
.btn-r-import:hover { background: #333; }
.btn-r-edit:hover { background: #007bff; }
.btn-r-delete:hover { background: #dc3545; }

/* NÚT GOLD CHÍNH */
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
  width: 100%; background: #fff; border: 1px solid #e0e0e0; padding: 12px 15px;
  border-radius: 8px; font-size: 13px; transition: 0.3s;
}
.r-input:focus { border-color: #D4AF37; outline: none; box-shadow: 0 0 0 0.25rem rgba(212, 175, 55, 0.15); }

/* KHU VỰC TẢI ẢNH */
.upload-royal-box {
  background: #fff; border: 2px dashed #D4AF37; border-radius: 12px;
  height: 250px; display: flex; align-items: center; justify-content: center; cursor: pointer; position: relative;
  transition: 0.3s;
}
.upload-royal-box:hover { background: #fdfbf7; }
.img-preview { max-height: 230px; object-fit: contain; }
.hint-text { text-align: center; color: #B38728; opacity: 0.7; }
.btn-remove-p { position: absolute; top: 10px; right: 10px; width: 28px; height: 28px; border-radius: 50%; background: #dc3545; color: white; border: none; display: flex; align-items: center; justify-content: center; }

/* THƯ VIỆN ẢNH */
.album-grid-royal { display: flex; flex-wrap: wrap; gap: 10px; }
.album-p-item { position: relative; width: 70px; height: 70px; background: #fff; border: 1px solid #eee; border-radius: 8px; padding: 5px; }
.album-p-item img { width: 100%; height: 100%; object-fit: contain; }
.btn-mini-x { position: absolute; top: -5px; right: -5px; width: 20px; height: 20px; border-radius: 50%; background: #dc3545; color: white; border: none; font-size: 10px; display: flex; align-items: center; justify-content: center; }
.album-p-add { width: 70px; height: 70px; background: #f8f9fa; border: 1px dashed #ccc; border-radius: 8px; display: flex; align-items: center; justify-content: center; cursor: pointer; color: #888; transition: 0.3s; }
.album-p-add:hover { border-color: #D4AF37; color: #D4AF37; }

/* SPINNER */
.spinner-royal { width: 40px; height: 40px; border: 3px solid #eee; border-top-color: #D4AF37; border-radius: 50%; animation: spin 1s linear infinite; margin: 0 auto; }
@keyframes spin { to { transform: rotate(360deg); } }
</style>