<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH TN TRAVELBUS | Thuê Xe Tự Lái & Có Tài Đà Nẵng - travelbus.com</title>
  <meta name="description" content="CÔNG TY TNHH TN TRAVELBUS (travelbus.com) - Dịch vụ cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng, Hội An, Bà Nà, Huế. Hotline: 0935.507.772." />

  <!-- Ảnh thumbnail chia sẻ link website (Open Graph & Twitter Card sử dụng Logo công ty) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="CÔNG TY TNHH TN TRAVELBUS" />
  <meta property="og:url" content="https://travelbus.com" />
  <meta property="og:title" content="CÔNG TY TNHH TN TRAVELBUS - Thuê Xe Du Lịch & Tự Lái Đà Nẵng" />
  <meta property="og:description" content="Cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài 4-29 chỗ, Limousine & tuyến điểm miền Trung. Địa chỉ: 04 Phước Lý 2, Hòa Khánh, Đà Nẵng. Hotline: 0935.507.772." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX&sz=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="525" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX&sz=w200" />

  <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0B4A7D',     /* Xanh dương đậm chủ đạo theo nhận diện thương hiệu Travelbus */
              dark: '#073257',        /* Xanh navy đậm cho thanh menu & footer */
              light: '#EAF3FA',       /* Nền xanh nhạt dịu mắt */
              accent: '#F58220',      /* Cam vàng nổi bật cho giá khuyến mãi & CTA */
              accentHover: '#DC6B0C',
              sale: '#D9381E',        /* Đỏ cam chuẩn badge giảm giá Flatsome */
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Biến màu đồng bộ theo tông màu thương hiệu logo để dễ tùy chỉnh trong Flatsome Theme Options */
    :root {
      --brand-primary: #0B4A7D;
      --brand-dark: #073257;
      --brand-accent: #F58220;
      --brand-sale: #D9381E;
      --text-main: #1E293B;
      --text-muted: #64748B;
      --border-soft: #E2E8F0;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: var(--text-main);
      background-color: #F8FAFC;
      overflow-x: hidden;
      width: 100%;
      margin: 0;
      padding: 0;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình, căn giữa tuyệt đối không lệch phải */
    .container-98 {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .container-98 {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* =====================================================================
       BANNER SLIDER:
       - Điện thoại: 300 x 250 px (tỷ lệ 6:5, căn giữa gọn, chữ cách xa viền)
       - Máy tính: 1920 x 1000 px (tỷ lệ 1920/1000, chữ nổi bật & cách xa viền)
    ===================================================================== */
    .banner-wrapper {
      width: 100%;
      position: relative;
      overflow: hidden;
      background-color: var(--brand-dark);
    }

    .banner-viewport {
      position: relative;
      width: 100%;
      /* Trên điện thoại chuẩn tỷ lệ 300x250 */
      max-width: 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      overflow: hidden;
      margin: 0 auto;
    }

    @media (max-width: 420px) {
      .banner-viewport {
        /* Đảm bảo kích thước hiển thị chuẩn 300x250 trên màn hình nhỏ gọn, không tràn viền */
        width: 100%;
        height: 250px;
        aspect-ratio: 300 / 250;
      }
    }

    @media (min-width: 768px) {
      .banner-viewport {
        /* Trên máy tính chuẩn tỷ lệ 1920 x 1000 px */
        width: 100%;
        height: auto;
        min-height: 380px;
        aspect-ratio: 1920 / 1000;
        max-height: 1000px;
      }
    }

    .banner-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.7s ease-in-out, visibility 0.7s ease-in-out;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .banner-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Khoảng đệm an toàn để toàn bộ chữ & ảnh nằm gọn bên trong và cách xa 4 viền banner */
    .banner-safe-area {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 24px 30px; /* Mobile: cách xa viền 300x250 */
    }

    @media (min-width: 640px) {
      .banner-safe-area {
        padding: 36px 56px;
      }
    }

    @media (min-width: 1024px) {
      .banner-safe-area {
        padding: 64px 96px; /* Desktop: cách rất xa viền banner 1920x1000 */
      }
    }

    @media (min-width: 1440px) {
      .banner-safe-area {
        padding: 80px 130px;
      }
    }

    /* Menu danh mục Flatsome: chữ nhỏ gọn, viết liền không xuống dòng bên trong tên danh mục */
    .nav-category-item {
      white-space: nowrap;
      font-size: 12.5px;
      font-weight: 600;
      letter-spacing: 0.01em;
      transition: color 0.2s ease, background-color 0.2s ease;
    }

    @media (min-width: 1280px) {
      .nav-category-item {
        font-size: 13px;
      }
    }

    /* Dropdown chuẩn Flatsome */
    .nav-dropdown-parent:hover .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* Tiêu đề khu vực chuẩn Flatsome (Section Title) */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E2E8F0;
      margin-bottom: 16px;
      padding-bottom: 8px;
      gap: 10px;
    }

    .flatsome-section-title h2 {
      position: relative;
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-primary);
      margin: 0;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid var(--brand-primary);
      line-height: 1.3;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 17px;
      }
    }

    /* Thẻ sản phẩm chuẩn Flatsome */
    .flatsome-product-card {
      background: #FFFFFF;
      border: 1px solid #E2E8F0;
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
    }

    .flatsome-product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px -6px rgba(11, 74, 125, 0.14);
      border-color: #CBD5E1;
    }

    /* Badge giảm giá % chuẩn Flatsome ở góc trái bên trên */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      background-color: var(--brand-sale);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      padding: 6px 8px;
      border-radius: 9999px;
      box-shadow: 0 2px 6px rgba(217, 56, 30, 0.3);
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không cắt chữ, không tràn viền */
    .flatsome-product-title {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 600;
      color: #1E293B;
      word-break: break-word;
      overflow-wrap: anywhere;
    }

    @media (min-width: 640px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }

    /* Ẩn thanh cuộn ngang của tab danh mục phụ trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi bật */
    @keyframes softPulse {
      0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
      100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
    }
    .hotline-pulse {
      animation: softPulse 2s infinite;
    }
  </style>
</head>

<body>
  <!-- =====================================================================
       HEADER 2 HÀNG CHUẨN FLATSOME:
       - Hàng trên: Logo gọn nhỏ, Thanh tìm kiếm, Giỏ hàng (KHÔNG để nút gọi ngay tránh tràn viền)
       - Hàng dưới: Danh mục sản phẩm viết liền trên 1 hàng trên máy tính
  ===================================================================== -->
  <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- HÀNG 1: Logo + Tìm kiếm + Giỏ hàng -->
    <div class="container-98 py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            type="button"
            id="mobile-menu-open"
            aria-label="Mở danh mục"
            class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light transition"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 shrink-0" title="CÔNG TY TNHH TN TRAVELBUS - travelbus.com">
            <img
              src="https://drive.google.com/thumbnail?id=1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX&sz=w400"
              alt="Logo CÔNG TY TNHH TN TRAVELBUS"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX', 'TN TRAVELBUS')"
              class="h-9 sm:h-10 md:h-11 w-auto max-w-[125px] sm:max-w-[150px] object-contain rounded"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-xs md:text-sm font-extrabold text-brand-primary tracking-tight">TN TRAVELBUS</span>
              <span class="text-[10px] font-medium text-slate-500">travelbus.com</span>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm ở hàng trên -->
        <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-3" role="search">
          <div class="relative flex items-center w-full">
            <input
              type="text"
              id="header-search-input"
              placeholder="Tìm xe 4 chỗ, 7 chỗ, VinFast, sân bay..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary hover:bg-brand-dark text-white flex items-center justify-center transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng ở hàng trên -->
        <button
          type="button"
          id="cart-open-btn"
          aria-label="Mở giỏ hàng đặt xe"
          class="flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full bg-brand-light hover:bg-brand-primary text-brand-primary hover:text-white border border-brand-primary/20 transition shrink-0 group"
        >
          <div class="relative flex items-center justify-center">
            <i class="fa-solid fa-cart-shopping text-sm sm:text-base"></i>
            <span
              id="cart-count-badge"
              class="absolute -top-2 -right-2.5 min-w-[17px] h-[17px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold flex items-center justify-center"
            >0</span>
          </div>
          <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ đặt xe</span>
        </button>
      </div>
    </div>

    <!-- HÀNG 2: Thanh danh mục trên máy tính (chữ nhỏ gọn, viết liền 1 hàng, không xuống dòng tên danh mục) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-dark text-white border-t border-white/10 w-full">
      <div class="container-98">
        <ul class="flex flex-wrap items-center justify-center gap-x-4 xl:gap-x-6 gap-y-1 py-2">
          <li>
            <a href="#trang-chu" class="nav-category-item inline-flex items-center px-2 py-1 rounded hover:bg-white/10 hover:text-amber-300">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="nav-category-item inline-flex items-center px-2 py-1 rounded hover:bg-white/10 hover:text-amber-300">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown: Thuê xe tự lái -->
          <li class="relative nav-dropdown-parent">
            <a
              href="#thue-xe-tu-lai"
              onclick="selectSelfDriveTab('all')"
              class="nav-category-item inline-flex items-center gap-1 px-2 py-1 rounded hover:bg-white/10 hover:text-amber-300"
            >
              <span>Thuê xe tự lái</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full pt-2 z-50 w-64">
              <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-1.5 text-xs font-medium">
                <li>
                  <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 4 chỗ tự lái</a>
                </li>
                <li>
                  <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('5-cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 5 chỗ tự lái</a>
                </li>
                <li>
                  <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('7-cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 7 chỗ tự lái</a>
                </li>
                <li>
                  <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
                </li>
                <li>
                  <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('so-san-tu-dong')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe số sàn / Số tự động</a>
                </li>
              </ul>
            </div>
          </li>

          <!-- Dropdown: Thuê xe có tài xế -->
          <li class="relative nav-dropdown-parent">
            <a
              href="#thue-xe-co-tai"
              class="nav-category-item inline-flex items-center gap-1 px-2 py-1 rounded hover:bg-white/10 hover:text-amber-300"
            >
              <span>Thuê xe có tài xế</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full pt-2 z-50 w-56">
              <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-1.5 text-xs font-medium">
                <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-4cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 4 chỗ có tài</a></li>
                <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-7cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 7 chỗ có tài</a></li>
                <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-16cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 16 chỗ</a></li>
                <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-29cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 29 chỗ</a></li>
                <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-limousine')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe Limousine cao cấp</a></li>
              </ul>
            </div>
          </li>

          <!-- Dropdown: Dịch vụ & Tuyến điểm -->
          <li class="relative nav-dropdown-parent">
            <a
              href="#dich-vu-tuyen-diem"
              class="nav-category-item inline-flex items-center gap-1 px-2 py-1 rounded hover:bg-white/10 hover:text-amber-300"
            >
              <span>Dịch vụ &amp; Tuyến điểm</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full pt-2 z-50 w-64">
              <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-1.5 text-xs font-medium">
                <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-sanbay')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Đưa đón sân bay Đà Nẵng</a></li>
                <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hoian')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
                <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-bana')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
                <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hue')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe đi Huế – Lăng Cô</a></li>
                <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-cuoi')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe cưới hỏi / Sự kiện</a></li>
                <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-thang')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe theo tháng</a></li>
              </ul>
            </div>
          </li>

          <li>
            <a href="#bang-gia" class="nav-category-item inline-flex items-center px-2 py-1 rounded hover:bg-white/10 hover:text-amber-300">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="nav-category-item inline-flex items-center px-2 py-1 rounded hover:bg-white/10 hover:text-amber-300">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" class="nav-category-item inline-flex items-center px-2 py-1 rounded hover:bg-white/10 hover:text-amber-300">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn ngang gọn đẹp trên điện thoại & máy tính bảng -->
    <div class="lg:hidden bg-brand-dark text-white border-t border-white/10">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2">
        <a href="#trang-chu" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-accent transition">Trang chủ</a>
        <a href="#gioi-thieu" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded-full hover:bg-white/15 transition">Giới thiệu</a>
        <a href="#thue-xe-tu-lai" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded-full hover:bg-white/15 transition">Thuê xe tự lái</a>
        <a href="#thue-xe-co-tai" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded-full hover:bg-white/15 transition">Thuê xe có tài xế</a>
        <a href="#dich-vu-tuyen-diem" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded-full hover:bg-white/15 transition">Dịch vụ &amp; Tuyến điểm</a>
        <a href="#bang-gia" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded-full hover:bg-white/15 transition">Bảng giá</a>
        <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded-full hover:bg-white/15 transition">Tin tức</a>
        <a href="#lien-he" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded-full hover:bg-white/15 transition">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- MENU TRƯỢT TRÊN ĐIỆN THOẠI (Mobile Drawer với đầy đủ danh mục con) -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden opacity-0 transition-opacity"></div>
  <aside
    id="mobile-drawer"
    class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[320px] bg-white z-50 -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col"
  >
    <div class="flex items-center justify-between px-4 py-3 bg-brand-dark text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://drive.google.com/thumbnail?id=1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX&sz=w200"
          alt="Logo TN Travelbus"
          referrerpolicy="no-referrer"
          onerror="handleDriveFallback(this, '1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX', 'TN')"
          class="h-8 w-auto bg-white rounded px-1 object-contain"
        />
        <span class="text-xs font-bold tracking-wide">TN TRAVELBUS</span>
      </div>
      <button type="button" id="mobile-menu-close" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto py-2 px-3 text-sm divide-y divide-slate-100">
      <a href="#trang-chu" class="mobile-nav-link block py-2.5 font-semibold text-slate-800 hover:text-brand-primary">Trang chủ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block py-2.5 font-semibold text-slate-800 hover:text-brand-primary">Giới thiệu</a>

      <!-- Accordion Thuê xe tự lái -->
      <div class="py-1.5">
        <button type="button" class="accordion-toggle w-full flex items-center justify-between py-1.5 font-semibold text-slate-800">
          <span>Thuê xe tự lái</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
        </button>
        <ul class="accordion-content hidden pl-3 pt-1 pb-2 space-y-1.5 text-xs text-slate-600">
          <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe 4 chỗ tự lái</a></li>
          <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('5-cho')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe 5 chỗ tự lái</a></li>
          <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('7-cho')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe 7 chỗ tự lái</a></li>
          <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe điện (VinFast VF5, VF6, VF7...)</a></li>
          <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('so-san-tu-dong')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe số sàn / Số tự động</a></li>
        </ul>
      </div>

      <!-- Accordion Thuê xe có tài xế -->
      <div class="py-1.5">
        <button type="button" class="accordion-toggle w-full flex items-center justify-between py-1.5 font-semibold text-slate-800">
          <span>Thuê xe có tài xế</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
        </button>
        <ul class="accordion-content hidden pl-3 pt-1 pb-2 space-y-1.5 text-xs text-slate-600">
          <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-4cho')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe 4 chỗ có tài</a></li>
          <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-7cho')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe 7 chỗ có tài</a></li>
          <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-16cho')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe 16 chỗ</a></li>
          <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-29cho')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe 29 chỗ</a></li>
          <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-limousine')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe Limousine cao cấp</a></li>
        </ul>
      </div>

      <!-- Accordion Dịch vụ & Tuyến điểm -->
      <div class="py-1.5">
        <button type="button" class="accordion-toggle w-full flex items-center justify-between py-1.5 font-semibold text-slate-800">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
        </button>
        <ul class="accordion-content hidden pl-3 pt-1 pb-2 space-y-1.5 text-xs text-slate-600">
          <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-sanbay')" class="mobile-nav-link block py-1 hover:text-brand-primary">Đưa đón sân bay Đà Nẵng</a></li>
          <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hoian')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
          <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-bana')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
          <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hue')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe đi Huế – Lăng Cô</a></li>
          <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-cuoi')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe cưới hỏi / Sự kiện</a></li>
          <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-thang')" class="mobile-nav-link block py-1 hover:text-brand-primary">Thuê xe theo tháng</a></li>
        </ul>
      </div>

      <a href="#bang-gia" class="mobile-nav-link block py-2.5 font-semibold text-slate-800 hover:text-brand-primary">Bảng giá</a>
      <a href="#tin-tuc" class="mobile-nav-link block py-2.5 font-semibold text-slate-800 hover:text-brand-primary">Tin tức</a>
      <a href="#lien-he" class="mobile-nav-link block py-2.5 font-semibold text-slate-800 hover:text-brand-primary">Liên hệ</a>
    </div>

    <div class="p-3 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
      <p class="font-semibold text-brand-primary">CÔNG TY TNHH TN TRAVELBUS</p>
      <p><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i>04 Phước Lý 2, Hòa Khánh, Đà Nẵng</p>
      <p><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>Hotline: 0935.507.772</p>
    </div>
  </aside>

  <!-- =====================================================================
       SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY / LẦN)
       - Máy tính: 1920 x 1000 px
       - Điện thoại: 300 x 250 px
       - Hình ảnh & chữ nằm trọn vẹn bên trong, cách xa viền banner
  ===================================================================== -->
  <section id="trang-chu" class="w-full bg-brand-dark">
    <div class="container-98 py-2 md:py-3">
      <div class="banner-wrapper rounded-xl shadow-lg border border-white/10">
        <div id="hero-banner-slider" class="banner-viewport">

          <!-- BANNER 1: Cho thuê xe tự lái & Xe điện VinFast -->
          <div class="banner-slide active" style="background: linear-gradient(115deg, #062542 0%, #0B4A7D 55%, #1262A1 100%);">
            <!-- Ảnh nền xe thực tế mờ nhẹ tạo chiều sâu -->
            <img
              src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
              alt="Thuê xe tự lái TN Travelbus Đà Nẵng"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', 'TN TRAVELBUS')"
              class="absolute inset-0 w-full h-full object-cover opacity-20 md:opacity-15 pointer-events-none"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#051F38]/92 via-[#08355D]/80 to-[#0B4A7D]/60 pointer-events-none"></div>

            <!-- Vùng an toàn cách xa 4 viền banner -->
            <div class="banner-safe-area gap-4 md:gap-10">
              <div class="w-full md:w-[58%] text-left text-white space-y-2 md:space-y-4">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.14em] text-amber-300">
                  CÔNG TY TNHH TN TRAVELBUS • ĐÀ NẴNG
                </p>
                <h1 class="text-[15px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow">
                  THUÊ XE TỰ LÁI ĐỜI MỚI<br />
                  <span class="text-amber-400">4 - 5 - 7 CHỖ &amp; XE ĐIỆN VINFAST</span>
                </h1>
                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-100 leading-snug max-w-xl">
                  Giao xe tận nơi sân bay Đà Nẵng &amp; khách sạn. Thủ tục nhanh gọn, xe sạch sẽ, bảo dưỡng định kỳ, giá tốt mỗi ngày.
                </p>
                <div class="pt-1 md:pt-3 flex flex-wrap items-center gap-2 md:gap-3">
                  <a
                    href="#thue-xe-tu-lai"
                    class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-md transition"
                  >
                    <span>Xem Xe Tự Lái</span>
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a
                    href="#form-bao-gia"
                    class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white font-semibold text-[11px] sm:text-xs md:text-sm border border-white/35 transition"
                  >
                    <span>Nhận Báo Giá</span>
                  </a>
                </div>
              </div>

              <!-- Khung hình xe sắc nét nằm gọn bên trong banner trên máy tính -->
              <div class="hidden md:flex md:w-[40%] items-center justify-center">
                <div class="w-full max-w-[520px] rounded-2xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10 p-2 backdrop-blur-sm">
                  <img
                    src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1000"
                    alt="Xe Carnival 2022 - TN Travelbus"
                    referrerpolicy="no-referrer"
                    onerror="handleDriveFallback(this, '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', 'CARNIVAL 2022')"
                    class="w-full aspect-[16/10] object-cover rounded-xl"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2: Thuê xe có tài xế & Tuyến điểm du lịch miền Trung -->
          <div class="banner-slide" style="background: linear-gradient(115deg, #072C4D 0%, #0D4F85 55%, #0F6599 100%);">
            <img
              src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1600"
              alt="Thuê xe có tài Limousine Đà Nẵng"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG', 'LIMOUSINE')"
              class="absolute inset-0 w-full h-full object-cover opacity-20 md:opacity-15 pointer-events-none"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#06223D]/92 via-[#0A3A63]/82 to-[#0E5185]/60 pointer-events-none"></div>

            <!-- Vùng an toàn cách xa 4 viền banner -->
            <div class="banner-safe-area gap-4 md:gap-10">
              <div class="w-full md:w-[58%] text-left text-white space-y-2 md:space-y-4">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.14em] text-amber-300">
                  DỊCH VỤ XE DU LỊCH CHUYÊN NGHIỆP • TRAVELBUS.COM
                </p>
                <h2 class="text-[15px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow">
                  XE CÓ TÀI 4 - 29 CHỖ &amp; LIMOUSINE<br />
                  <span class="text-amber-400">SÂN BAY • HỘI AN • BÀ NÀ • HUẾ</span>
                </h2>
                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-100 leading-snug max-w-xl">
                  Tài xế thông thạo tuyến điểm, đón đúng giờ 24/7, hợp đồng trọn gói minh bạch không phát sinh chi phí.
                </p>
                <div class="pt-1 md:pt-3 flex flex-wrap items-center gap-2 md:gap-3">
                  <a
                    href="#dich-vu-tuyen-diem"
                    class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-md transition"
                  >
                    <span>Khám Phá Tuyến Điểm</span>
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a
                    href="#bang-gia"
                    class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white font-semibold text-[11px] sm:text-xs md:text-sm border border-white/35 transition"
                  >
                    <span>Xem Bảng Giá</span>
                  </a>
                </div>
              </div>

              <!-- Khung hình xe Limousine nằm gọn bên trong banner trên máy tính -->
              <div class="hidden md:flex md:w-[40%] items-center justify-center">
                <div class="w-full max-w-[520px] rounded-2xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10 p-2 backdrop-blur-sm">
                  <img
                    src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1000"
                    alt="Thuê xe Limousine cao cấp Đà Nẵng"
                    referrerpolicy="no-referrer"
                    onerror="handleDriveFallback(this, '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG', 'LIMOUSINE CAO CẤP')"
                    class="w-full aspect-[16/10] object-cover rounded-xl"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển trái / phải gọn gàng sát mép, không che chữ -->
          <button
            type="button"
            id="banner-prev"
            aria-label="Banner trước"
            class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-brand-accent text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-left text-[11px] md:text-sm"></i>
          </button>
          <button
            type="button"
            id="banner-next"
            aria-label="Banner tiếp theo"
            class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-brand-accent text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-right text-[11px] md:text-sm"></i>
          </button>

          <!-- Chấm chỉ báo 2 banner -->
          <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" data-slide="0" aria-label="Chuyển banner 1" class="banner-dot w-6 h-2 rounded-full bg-amber-400 transition-all"></button>
            <button type="button" data-slide="1" aria-label="Chuyển banner 2" class="banner-dot w-2.5 h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- KHU VỰC KẾT QUẢ TÌM KIẾM NHANH (Chỉ hiện khi người dùng tìm kiếm) -->
  <section id="search-results-section" class="hidden container-98 pt-5">
    <div class="bg-white rounded-xl border border-brand-primary/20 p-4 shadow-sm">
      <div class="flex items-center justify-between gap-2 pb-3 mb-4 border-b border-slate-200">
        <h2 id="search-results-title" class="text-sm sm:text-base font-bold text-brand-primary">Kết quả tìm kiếm</h2>
        <button
          type="button"
          id="clear-search-btn"
          class="text-xs font-semibold text-slate-600 hover:text-brand-sale px-2.5 py-1 rounded-lg bg-slate-100"
        >
          <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
        </button>
      </div>
      <div id="search-results-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </div>
  </section>

  <!-- =====================================================================
       MAIN CONTENT - CẤU TRÚC SECTION ĐƠN GIẢN CHUẨN UX BUILDER FLATSOME
  ===================================================================== -->
  <main class="container-98 py-6 sm:py-8 space-y-10 sm:space-y-12">

    <!-- SECTION 2: GIỚI THIỆU NGẮN GỌN CHUẨN UX BUILDER (2 CỘT) -->
    <section id="gioi-thieu" class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
        <div class="lg:col-span-7 space-y-3">
          <div class="flatsome-section-title">
            <h2>Giới thiệu CÔNG TY TNHH TN TRAVELBUS</h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            <strong class="text-brand-primary">CÔNG TY TNHH TN TRAVELBUS</strong> (Website: <strong>travelbus.com</strong>) là đơn vị chuyên cung cấp dịch vụ <strong>cho thuê xe tự lái</strong>, <strong>thuê xe có tài xế</strong> và <strong>xe du lịch tuyến điểm</strong> uy tín hàng đầu tại Thành phố Đà Nẵng và khu vực miền Trung.
          </p>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            Với dàn xe đời mới từ 4 chỗ, 5 chỗ gầm cao, 7 chỗ gia đình, xe điện <strong>VinFast VF5, VF6, VF7</strong> đến xe du lịch 16 chỗ, 29 chỗ và Limousine cao cấp, chúng tôi cam kết giao xe đúng hẹn, nội thất sạch sẽ, bảo dưỡng định kỳ và giá cước minh bạch.
          </p>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-1">
            <div class="bg-brand-light/60 rounded-lg p-2.5 text-center border border-brand-primary/10">
              <div class="text-base sm:text-lg font-extrabold text-brand-primary">100%</div>
              <div class="text-[11px] text-slate-600 font-medium">Xe đời mới</div>
            </div>
            <div class="bg-brand-light/60 rounded-lg p-2.5 text-center border border-brand-primary/10">
              <div class="text-base sm:text-lg font-extrabold text-brand-primary">24/7</div>
              <div class="text-[11px] text-slate-600 font-medium">Hỗ trợ nhanh</div>
            </div>
            <div class="bg-brand-light/60 rounded-lg p-2.5 text-center border border-brand-primary/10">
              <div class="text-base sm:text-lg font-extrabold text-brand-primary">5 Phút</div>
              <div class="text-[11px] text-slate-600 font-medium">Thủ tục gọn</div>
            </div>
            <div class="bg-brand-light/60 rounded-lg p-2.5 text-center border border-brand-primary/10">
              <div class="text-base sm:text-lg font-extrabold text-brand-primary">0đ</div>
              <div class="text-[11px] text-slate-600 font-medium">Phí ẩn phát sinh</div>
            </div>
          </div>
        </div>

        <div class="lg:col-span-5 grid grid-cols-2 gap-2.5">
          <div class="rounded-lg overflow-hidden border border-slate-200">
            <img
              src="https://drive.google.com/thumbnail?id=1cK8uMNucSxTTQaeBliWThdlksb9C5o05&sz=w800"
              alt="Xe Mazda CX5 2021 TN Travelbus"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '1cK8uMNucSxTTQaeBliWThdlksb9C5o05', 'XE CX5 2021')"
              class="w-full aspect-[4/3] object-cover"
            />
          </div>
          <div class="rounded-lg overflow-hidden border border-slate-200">
            <img
              src="https://drive.google.com/thumbnail?id=1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM&sz=w800"
              alt="Xe điện VinFast VF7 TN Travelbus"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM', 'VINFAST VF7')"
              class="w-full aspect-[4/3] object-cover"
            />
          </div>
          <div class="col-span-2 bg-slate-50 rounded-lg p-3 border border-slate-200 flex items-center justify-between gap-2">
            <div class="text-xs text-slate-700">
              <span class="font-bold text-brand-primary block">Trụ sở tại Đà Nẵng</span>
              <span>04 Phước Lý 2, Phường Hòa Khánh, TP Đà Nẵng</span>
            </div>
            <a href="#ban-do-fanpage" class="shrink-0 text-xs font-semibold text-brand-accent hover:underline">Xem bản đồ</a>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 3: THUÊ XE TỰ LÁI (Chia tab rõ ràng 4 chỗ / 5 chỗ / 7 chỗ / Xe điện / Số sàn - Số tự động)
    ===================================================================== -->
    <section id="thue-xe-tu-lai" class="space-y-4">
      <div class="flatsome-section-title flex-wrap">
        <h2>Thuê xe tự lái Đà Nẵng</h2>
        <span class="text-xs text-slate-500 font-medium">Giao nhận xe tận nơi • Thủ tục đơn giản</span>
      </div>

      <!-- Thanh lọc danh mục con Thuê xe tự lái -->
      <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1" id="self-drive-tabs">
        <button type="button" data-tab="all" onclick="selectSelfDriveTab('all')" class="sd-tab-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-primary text-white transition">Tất cả xe tự lái</button>
        <button type="button" data-tab="4-cho" onclick="selectSelfDriveTab('4-cho')" class="sd-tab-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Thuê xe 4 chỗ tự lái</button>
        <button type="button" data-tab="5-cho" onclick="selectSelfDriveTab('5-cho')" class="sd-tab-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Thuê xe 5 chỗ tự lái</button>
        <button type="button" data-tab="7-cho" onclick="selectSelfDriveTab('7-cho')" class="sd-tab-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Thuê xe 7 chỗ tự lái</button>
        <button type="button" data-tab="xe-dien" onclick="selectSelfDriveTab('xe-dien')" class="sd-tab-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Thuê xe điện (VinFast VF5, VF6, VF7...)</button>
        <button type="button" data-tab="so-san-tu-dong" onclick="selectSelfDriveTab('so-san-tu-dong')" class="sd-tab-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Thuê xe số sàn / Số tự động</button>
      </div>

      <!-- Khung bộ lọc phụ Số sàn / Số tự động (chỉ hiện khi chọn tab số sàn / số tự động) -->
      <div id="transmission-filter-bar" class="hidden flex flex-wrap items-center gap-2 bg-brand-light/70 p-2.5 rounded-lg border border-brand-primary/15">
        <span class="text-xs font-semibold text-brand-primary mr-1">Chọn hộp số:</span>
        <button type="button" onclick="filterTransmission('all')" class="trans-btn px-3 py-1 rounded-md text-xs font-semibold bg-brand-primary text-white">Tất cả hộp số</button>
        <button type="button" onclick="filterTransmission('Số tự động')" class="trans-btn px-3 py-1 rounded-md text-xs font-semibold bg-white text-slate-700 border border-slate-200">Xe Số Tự Động (AT)</button>
        <button type="button" onclick="filterTransmission('Số sàn')" class="trans-btn px-3 py-1 rounded-md text-xs font-semibold bg-white text-slate-700 border border-slate-200">Xe Số Sàn (MT - Hỗ trợ đặt riêng)</button>
        <button type="button" onclick="filterTransmission('Xe điện')" class="trans-btn px-3 py-1 rounded-md text-xs font-semibold bg-white text-slate-700 border border-slate-200">Xe Điện Tự Động (EV)</button>
      </div>

      <!-- Lưới sản phẩm Thuê xe tự lái (2 cột trên điện thoại, 4 cột trên máy tính) -->
      <div id="self-drive-container" class="space-y-6"></div>
    </section>

    <!-- =====================================================================
         SECTION 4: THUÊ XE CÓ TÀI XẾ
    ===================================================================== -->
    <section id="thue-xe-co-tai" class="space-y-4">
      <div class="flatsome-section-title flex-wrap">
        <h2>Thuê xe có tài xế</h2>
        <span class="text-xs text-slate-500 font-medium">4 chỗ • 7 chỗ • 16 chỗ • 29 chỗ • Limousine</span>
      </div>
      <div id="with-driver-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- =====================================================================
         SECTION 5: DỊCH VỤ & TUYẾN ĐIỂM
    ===================================================================== -->
    <section id="dich-vu-tuyen-diem" class="space-y-4">
      <div class="flatsome-section-title flex-wrap">
        <h2>Dịch vụ &amp; Tuyến điểm du lịch</h2>
        <span class="text-xs text-slate-500 font-medium">Sân bay Đà Nẵng • Hội An • Bà Nà • Huế • Cưới hỏi • Theo tháng</span>
      </div>
      <div id="services-routes-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 xl:grid-cols-6 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- =====================================================================
         SECTION 6: BẢNG GIÁ THAM KHẢO
    ===================================================================== -->
    <section id="bang-gia" class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
      <div class="flatsome-section-title flex-wrap">
        <h2>Bảng giá thuê xe tham khảo</h2>
        <span class="text-xs text-slate-500 font-medium">Áp dụng tại Đà Nẵng &amp; tuyến điểm miền Trung</span>
      </div>

      <div class="overflow-x-auto">
        <table class="w-full text-left border-collapse min-w-[560px]">
          <thead>
            <tr class="bg-brand-dark text-white text-xs">
              <th class="py-2.5 px-3 rounded-tl-lg font-semibold">Danh mục / Tuyến xe</th>
              <th class="py-2.5 px-3 font-semibold">Dòng xe tiêu biểu</th>
              <th class="py-2.5 px-3 font-semibold">Hình thức</th>
              <th class="py-2.5 px-3 font-semibold text-right">Giá ưu đãi</th>
              <th class="py-2.5 px-3 rounded-tr-lg font-semibold text-center">Đặt nhanh</th>
            </tr>
          </thead>
          <tbody class="text-xs sm:text-[13px] divide-y divide-slate-200 text-slate-700">
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-brand-primary">Thuê xe 4 chỗ tự lái</td>
              <td class="py-2.5 px-3">Vios 2021 AT, Kia Cerato 2020 AT, Mazda 3, Elantra</td>
              <td class="py-2.5 px-3">Theo ngày (24h)</td>
              <td class="py-2.5 px-3 text-right font-bold text-brand-sale">650.000đ – 750.000đ</td>
              <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe 4 chỗ tự lái')" class="inline-block px-2.5 py-1 rounded bg-brand-light text-brand-primary font-semibold hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-brand-primary">Thuê xe 5 chỗ gầm cao tự lái</td>
              <td class="py-2.5 px-3">Peugeot 3008, Mazda CX5, Mazda CX-3, Kia Sonet</td>
              <td class="py-2.5 px-3">Theo ngày (24h)</td>
              <td class="py-2.5 px-3 text-right font-bold text-brand-sale">800.000đ – 1.050.000đ</td>
              <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe 5 chỗ tự lái')" class="inline-block px-2.5 py-1 rounded bg-brand-light text-brand-primary font-semibold hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-brand-primary">Thuê xe 7 chỗ tự lái</td>
              <td class="py-2.5 px-3">Xpander 2022 AT, Sedona 2019, Sorento 2021, Carnival 2022</td>
              <td class="py-2.5 px-3">Theo ngày (24h)</td>
              <td class="py-2.5 px-3 text-right font-bold text-brand-sale">850.000đ – 1.550.000đ</td>
              <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe 7 chỗ tự lái')" class="inline-block px-2.5 py-1 rounded bg-brand-light text-brand-primary font-semibold hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-brand-primary">Thuê xe điện VinFast</td>
              <td class="py-2.5 px-3">VinFast VF5, VinFast VF6, VinFast VF7</td>
              <td class="py-2.5 px-3">Theo ngày (24h)</td>
              <td class="py-2.5 px-3 text-right font-bold text-brand-sale">700.000đ – 1.150.000đ</td>
              <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe điện VinFast')" class="inline-block px-2.5 py-1 rounded bg-brand-light text-brand-primary font-semibold hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-brand-primary">Thuê xe có tài (4 - 29 chỗ &amp; Limousine)</td>
              <td class="py-2.5 px-3">Xe 4 chỗ, 7 chỗ, 16 chỗ, 29 chỗ, Limousine VIP</td>
              <td class="py-2.5 px-3">Trọn gói có tài xế</td>
              <td class="py-2.5 px-3 text-right font-bold text-brand-sale">950.000đ – 2.800.000đ</td>
              <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe có tài xế')" class="inline-block px-2.5 py-1 rounded bg-brand-light text-brand-primary font-semibold hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-brand-primary">Đưa đón sân bay / Hội An / Bà Nà / Huế</td>
              <td class="py-2.5 px-3">Xe riêng đời mới 4-7-16 chỗ đón tận nơi</td>
              <td class="py-2.5 px-3">1 chiều / Khứ hồi</td>
              <td class="py-2.5 px-3 text-right font-bold text-brand-sale">Từ 200.000đ / lượt</td>
              <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Đưa đón sân bay / Tuyến điểm')" class="inline-block px-2.5 py-1 rounded bg-brand-light text-brand-primary font-semibold hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
            </tr>
          </tbody>
        </table>
      </div>
      <p class="mt-3 text-[11.5px] text-slate-500">
        * Lưu ý: Giá có thể thay đổi nhẹ vào dịp Lễ, Tết hoặc theo lịch trình chi tiết. Liên hệ <strong>0935.507.772</strong> để nhận báo giá chính xác nhất trong 2 phút.
      </p>
    </section>

    <!-- =====================================================================
         SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
    ===================================================================== -->
    <section id="form-bao-gia" class="bg-gradient-to-br from-brand-dark to-brand-primary rounded-xl p-4 sm:p-6 md:p-8 text-white shadow-md">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
        <div class="lg:col-span-5 space-y-3">
          <p class="text-xs font-bold uppercase tracking-wider text-amber-300">Tư vấn &amp; Giữ xe nhanh chóng</p>
          <h2 class="text-xl sm:text-2xl font-extrabold leading-snug">Gửi Yêu Cầu &amp; Nhận Báo Giá Thuê Xe Ngay</h2>
          <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
            Điền thông tin lịch trình của quý khách, nhân viên <strong>CÔNG TY TNHH TN TRAVELBUS</strong> sẽ gọi điện hoặc nhắn Zalo báo giá ưu đãi và giữ xe tốt nhất trong vòng 5 phút.
          </p>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-100 pt-1">
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-amber-400"></i><span>Miễn phí tư vấn lịch trình Đà Nẵng – Hội An – Bà Nà – Huế</span></li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-amber-400"></i><span>Hỗ trợ xuất hóa đơn VAT cho doanh nghiệp, công ty</span></li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-amber-400"></i><span>Hỗ trợ giao xe tận sân bay Đà Nẵng, ga tàu, khách sạn</span></li>
          </ul>
        </div>

        <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 sm:p-6 shadow-lg">
          <form id="quote-request-form" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                <input type="text" id="q-name" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                <input type="tel" id="q-phone" required placeholder="Ví dụ: 0935.507.772" class="w-full px-3 py-2 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ / Dòng xe quan tâm *</label>
                <select id="q-service" class="w-full px-3 py-2 text-xs sm:text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-primary">
                  <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</option>
                  <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái (Peugeot 3008, CX5, CX-3, Sonet)</option>
                  <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái (Sedona, Xpander, Carnival, Sorento)</option>
                  <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7)</option>
                  <option value="Thuê xe có tài xế">Thuê xe có tài xế (4, 7, 16, 29 chỗ, Limousine)</option>
                  <option value="Đưa đón sân bay / Tuyến điểm">Đưa đón sân bay / Hội An / Bà Nà / Huế</option>
                  <option value="Thuê xe cưới hỏi / Theo tháng">Thuê xe cưới hỏi / Sự kiện / Theo tháng</option>
                </select>
              </div>
              <div>
                <label for="q-date" class="block text-xs font-semibold text-slate-700 mb-1">Ngày dự kiến nhận xe</label>
                <input type="date" id="q-date" class="w-full px-3 py-2 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary" />
              </div>
            </div>

            <div>
              <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú điểm đón / Số ngày thuê / Yêu cầu thêm</label>
              <textarea id="q-note" rows="2" placeholder="Ví dụ: Giao xe tại sân bay Đà Nẵng lúc 9h sáng, thuê 3 ngày..." class="w-full px-3 py-2 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary"></textarea>
            </div>

            <div id="quote-feedback" class="hidden rounded-lg p-3 text-xs font-medium"></div>

            <button
              type="submit"
              class="w-full py-2.5 px-5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-sm shadow transition flex items-center justify-center gap-2"
            >
              <i class="fa-solid fa-paper-plane"></i>
              <span>Gửi Yêu Cầu Báo Giá Ngay</span>
            </button>
          </form>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 8: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & CẨM NANG)
    ===================================================================== -->
    <section id="tin-tuc" class="space-y-4">
      <div class="flatsome-section-title flex-wrap">
        <h2>Tin tức &amp; Kinh nghiệm thuê xe</h2>
        <span class="text-xs text-slate-500 font-medium">Cẩm nang du lịch Đà Nẵng – Miền Trung</span>
      </div>

      <div id="news-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
    </section>

    <!-- =====================================================================
         SECTION 9: GOOGLE MAP & FANPAGE FACEBOOK NGAY TRÊN TRANG CHỦ
    ===================================================================== -->
    <section id="ban-do-fanpage" class="grid grid-cols-1 lg:grid-cols-12 gap-5">
      <!-- Cột trái: Bản đồ Google Map -->
      <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 p-4 shadow-sm flex flex-col">
        <div class="flatsome-section-title">
          <h2>Bản đồ chỉ đường Google Maps</h2>
          <a
            href="https://www.google.com/maps/search/?api=1&query=04+Ph%C6%B0%E1%BB%9Bc+L%C3%BD+2,+Ph%C6%B0%E1%BB%9Dng+H%C3%B2a+Kh%C3%A1nh,+TP+%C4%90%C3%A0+N%E1%BA%B5ng"
            target="_blank"
            rel="noopener noreferrer"
            class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap"
          >
            Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-0.5"></i>
          </a>
        </div>
        <p class="text-xs text-slate-600 mb-3">
          <i class="fa-solid fa-location-dot text-brand-sale mr-1.5"></i>
          <strong>Địa chỉ:</strong> 04 Phước Lý 2, Phường Hòa Khánh, TP Đà Nẵng
        </p>
        <div class="w-full flex-1 min-h-[280px] sm:min-h-[320px] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
          <iframe
            title="Bản đồ CÔNG TY TNHH TN TRAVELBUS - 04 Phước Lý 2, Hòa Khánh, Đà Nẵng"
            src="https://maps.google.com/maps?q=04%20Ph%C6%B0%E1%BB%9Bc%20L%C3%BD%202,%20H%C3%B2a%20Kh%C3%A1nh,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
            class="w-full h-full min-h-[280px] sm:min-h-[320px] border-0"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>
      </div>

      <!-- Cột phải: Fanpage Facebook ra ngoài trang chủ -->
      <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 p-4 shadow-sm flex flex-col">
        <div class="flatsome-section-title">
          <h2>Fanpage Facebook chính thức</h2>
        </div>

        <!-- Khung hiển thị Fanpage Facebook chuyên nghiệp (không lỗi iframe) -->
        <div class="rounded-xl border border-slate-200 overflow-hidden flex-1 flex flex-col bg-slate-50">
          <!-- Ảnh bìa Fanpage -->
          <div class="relative h-32 sm:h-36 bg-brand-dark overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w1000"
              alt="Ảnh bìa Fanpage TN Travelbus"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs', 'TN TRAVELBUS FANPAGE')"
              class="w-full h-full object-cover opacity-75"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
            <div class="absolute bottom-3 left-3 right-3 flex items-end gap-3">
              <div class="w-14 h-14 rounded-lg bg-white p-1 shadow-md border border-slate-200 shrink-0 flex items-center justify-center">
                <img
                  src="https://drive.google.com/thumbnail?id=1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX&sz=w300"
                  alt="Avatar Fanpage TN Travelbus"
                  referrerpolicy="no-referrer"
                  onerror="handleDriveFallback(this, '1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX', 'TN')"
                  class="w-full h-full object-contain"
                />
              </div>
              <div class="text-white min-w-0">
                <h3 class="text-sm font-bold truncate">TN TRAVELBUS - Thuê Xe Đà Nẵng</h3>
                <p class="text-[11px] text-slate-200">Dịch vụ cho thuê xe tự lái &amp; du lịch • 0935.507.772</p>
              </div>
            </div>
          </div>

          <!-- Nội dung bài đăng nổi bật trên Fanpage -->
          <div class="p-3.5 flex-1 flex flex-col justify-between space-y-3">
            <div class="bg-white rounded-lg border border-slate-200 p-3 space-y-2 text-xs text-slate-700">
              <div class="flex items-center justify-between text-[11px] text-slate-500">
                <span class="font-semibold text-brand-primary"><i class="fa-brands fa-facebook text-[#1877F2] mr-1"></i>TN TRAVELBUS</span>
                <span>Cập nhật mỗi ngày</span>
              </div>
              <p class="leading-relaxed">
                Sẵn dàn xe tự lái 4 - 5 - 7 chỗ, xe điện VinFast VF5/VF6/VF7 và xe có tài 4 - 29 chỗ, Limousine phục vụ khách du lịch Đà Nẵng, Hội An, Bà Nà Hills, Huế. Giao xe tận sân bay nhanh chóng!
              </p>
              <div class="grid grid-cols-3 gap-1.5 pt-1">
                <img src="https://drive.google.com/thumbnail?id=14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0&sz=w400" alt="Vios 2021" referrerpolicy="no-referrer" onerror="handleDriveFallback(this, '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0', 'VIOS')" class="w-full aspect-[4/3] object-cover rounded" />
                <img src="https://drive.google.com/thumbnail?id=1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B&sz=w400" alt="Xpander 2022" referrerpolicy="no-referrer" onerror="handleDriveFallback(this, '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B', 'XPANDER')" class="w-full aspect-[4/3] object-cover rounded" />
                <img src="https://drive.google.com/thumbnail?id=1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU&sz=w400" alt="Vinfast VF6" referrerpolicy="no-referrer" onerror="handleDriveFallback(this, '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU', 'VF6')" class="w-full aspect-[4/3] object-cover rounded" />
              </div>
            </div>

            <div class="grid grid-cols-2 gap-2">
              <a
                href="https://www.facebook.com/search/top?q=TN%20TRAVELBUS"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1465CE] text-white text-xs font-bold transition"
              >
                <i class="fa-brands fa-facebook"></i>
                <span>Theo dõi Fanpage</span>
              </a>
              <a
                href="https://zalo.me/0935507772"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition"
              >
                <i class="fa-solid fa-comments"></i>
                <span>Nhắn tin tư vấn</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- =====================================================================
       FOOTER LIÊN HỆ CHUẨN FLATSOME (4 CỘT)
  ===================================================================== -->
  <footer id="lien-he" class="bg-brand-dark text-slate-200 mt-8 border-t-4 border-brand-accent">
    <div class="container-98 py-8 sm:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-[13px]">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX&sz=w300"
              alt="Logo CÔNG TY TNHH TN TRAVELBUS"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '1Byw8HCwsxmGtFG1Y5dyloV64CkxO5tWX', 'TN TRAVELBUS')"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
            />
            <div>
              <div class="font-extrabold text-white text-sm">CÔNG TY TNHH TN TRAVELBUS</div>
              <div class="text-[11px] text-amber-300">travelbus.com</div>
            </div>
          </div>
          <p class="text-slate-300 leading-relaxed">
            Đơn vị chuyên cho thuê xe tự lái, xe điện VinFast, xe có tài 4–29 chỗ, Limousine và đưa đón sân bay, du lịch Đà Nẵng – Hội An – Bà Nà – Huế.
          </p>
          <ul class="space-y-1.5 text-slate-200">
            <li><i class="fa-solid fa-location-dot text-brand-accent w-4"></i>04 Phước Lý 2, Phường Hòa Khánh, TP Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-brand-accent w-4"></i>Hotline / Zalo: <a href="tel:0935507772" class="font-bold text-amber-300 hover:underline">0935.507.772</a></li>
            <li><i class="fa-solid fa-globe text-brand-accent w-4"></i>Website: <a href="https://travelbus.com" class="hover:underline">travelbus.com</a></li>
            <li><i class="fa-solid fa-file-invoice text-brand-accent w-4"></i>MST: 0402304199</li>
          </ul>
        </div>

        <!-- Cột 2: Thuê xe tự lái -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2">Thuê xe tự lái</h3>
          <ul class="space-y-2 text-slate-300">
            <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho')" class="hover:text-amber-300 transition">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('5-cho')" class="hover:text-amber-300 transition">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('7-cho')" class="hover:text-amber-300 transition">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien')" class="hover:text-amber-300 transition">Thuê xe điện VinFast (VF5, VF6, VF7)</a></li>
            <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('so-san-tu-dong')" class="hover:text-amber-300 transition">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </div>

        <!-- Cột 3: Xe có tài & Tuyến điểm -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2">Xe có tài &amp; Tuyến điểm</h3>
          <ul class="space-y-2 text-slate-300">
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe 4 chỗ, 7 chỗ có tài</a></li>
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe 16 chỗ, 29 chỗ, Limousine</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe đi Hội An – Bà Nà – Huế</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe cưới hỏi / Thuê xe theo tháng</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2">Hỗ trợ khách hàng</h3>
          <ul class="space-y-2 text-slate-300">
            <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thuê xe mới nhất</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Yêu cầu báo giá trực tuyến</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Kinh nghiệm thuê xe tự lái Đà Nẵng</a></li>
            <li><span class="text-slate-300">Thời gian làm việc: 24/7 (Cả Thứ 7, CN &amp; Lễ)</span></li>
          </ul>
        </div>
      </div>
    </div>

    <div class="bg-[#05233E] py-3 border-t border-white/10">
      <div class="container-98 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-slate-400">
        <p>© 2026 CÔNG TY TNHH TN TRAVELBUS (travelbus.com). Bảo lưu mọi quyền.</p>
        <p>Địa chỉ: 04 Phước Lý 2, Phường Hòa Khánh, TP Đà Nẵng • Hotline: 0935.507.772</p>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (Tương thích PC & Mobile)
  ===================================================================== -->
  <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/search/top?q=TN%20TRAVELBUS"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Liên hệ Facebook TN Travelbus"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1262CA] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition-transform hover:scale-105"
    >
      <span class="hidden md:inline text-xs font-bold pl-1">Facebook</span>
      <span class="w-6 h-6 flex items-center justify-center"><i class="fa-brands fa-facebook-f text-base"></i></span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0935507772"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0935.507.772"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054D1] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition-transform hover:scale-105"
    >
      <span class="hidden md:inline text-xs font-bold pl-1">Zalo</span>
      <span class="w-6 h-6 flex items-center justify-center font-extrabold text-[11px] tracking-tighter border border-white/70 rounded-full">Zalo</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0935507772"
      aria-label="Gọi Hotline 0935.507.772"
      class="hotline-pulse flex items-center gap-2 bg-[#DC2626] hover:bg-[#B91C1C] text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition-transform hover:scale-105"
    >
      <span class="hidden sm:inline text-xs font-extrabold">0935.507.772</span>
      <span class="w-6 h-6 flex items-center justify-center"><i class="fa-solid fa-phone-volume text-sm"></i></span>
    </a>

    <!-- Nút Lên đầu trang -->
    <button
      type="button"
      id="scroll-top-btn"
      aria-label="Lên đầu trang"
      class="hidden w-9 h-9 rounded-full bg-brand-dark/90 hover:bg-brand-accent text-white shadow-lg flex items-center justify-center transition"
    >
      <i class="fa-solid fa-arrow-up text-xs"></i>
    </button>
  </div>

  <!-- =====================================================================
       GIỎ ĐẶT XE TRƯỢT PHẢI (Flatsome Cart Drawer)
  ===================================================================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden"></div>
  <aside
    id="cart-drawer"
    class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 translate-x-full transition-transform duration-300 shadow-2xl flex flex-col"
  >
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-dark text-white">
      <h3 class="text-sm font-bold"><i class="fa-solid fa-cart-shopping mr-2 text-amber-400"></i>Giỏ đặt xe của bạn</h3>
      <button type="button" id="cart-close-btn" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3 text-xs"></div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold">
        <span class="text-slate-700">Tạm tính:</span>
        <span id="cart-total-price" class="text-brand-sale text-base">0đ</span>
      </div>
      <button
        type="button"
        id="cart-checkout-btn"
        class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm transition"
      >
        Chuyển sang form xác nhận đặt xe
      </button>
    </div>
  </aside>

  <!-- =====================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM & MODAL ĐỌC TIN TỨC
  ===================================================================== -->
  <div id="detail-modal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200 relative">
      <button
        type="button"
        id="detail-modal-close"
        aria-label="Đóng cửa sổ"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detail-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- THÔNG BÁO TOAST NHẸ NHÀNG (Không dùng alert) -->
  <div id="toast-box" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-brand-dark text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-full shadow-xl border border-white/15"></div>

  <!-- =====================================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM CHUẨN, BANNER 3S, GIỎ HÀNG & TÌM KIẾM
  ===================================================================== -->
  <script>
    /**
     * Hàm dự phòng khi tải ảnh từ Google Drive:
     * Bước 1: thử lh3.googleusercontent.com
     * Bước 2: nếu vẫn lỗi, hiển thị ảnh placeholder sạch đẹp theo màu thương hiệu
     */
    function handleDriveFallback(imgEl, fileId, labelText) {
      try {
        const attempt = parseInt(imgEl.dataset.fallbackAttempt || '0', 10);
        if (attempt === 0) {
          imgEl.dataset.fallbackAttempt = '1';
          imgEl.src = 'https://lh3.googleusercontent.com/d/' + fileId + '=w1000';
        } else {
          imgEl.onerror = null;
          imgEl.src = 'https://placehold.co/800x600/0B4A7D/FFFFFF?text=' + encodeURIComponent(labelText || 'TN TRAVELBUS');
        }
      } catch (err) {
        imgEl.onerror = null;
      }
    }

    /** Tạo URL hiển thị trực tiếp từ Google Drive ID */
    function driveImg(id, size = 'w1000') {
      return `https://drive.google.com/thumbnail?id=${id}&sz=${size}`;
    }

    /** Định dạng tiền tệ VNĐ chuẩn Flatsome */
    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + 'đ';
    }

    /** Tính % giảm giá */
    function calcDiscountPercent(original, sale) {
      if (!original || original <= sale) return 0;
      return Math.round(((original - sale) / original) * 100);
    }

    /* =====================================================================
       TOÀN BỘ DỮ LIỆU SẢN PHẨM & DỊCH VỤ THEO ĐÚNG YÊU CẦU & ẢNH GOOGLE DRIVE
    ===================================================================== */
    const PRODUCTS = [
      // --- THUÊ XE 4 CHỖ TỰ LÁI ---
      {
        id: 'sd-4-vios',
        name: 'XE VIOS 2021 AT',
        group: 'self-drive',
        subCategory: '4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '4 - 5 chỗ (Sedan)',
        fuel: 'Xăng tiết kiệm',
        unit: '/ngày',
        originalPrice: 750000,
        salePrice: 650000,
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        desc: 'Toyota Vios 2021 số tự động (AT) bền bỉ, cực kỳ tiết kiệm nhiên liệu, điều hòa mát sâu, rất phù hợp di chuyển nội thành Đà Nẵng và đi Hội An, Bà Nà.'
      },
      {
        id: 'sd-4-cerato',
        name: 'XE KIA CERATO 2020 AT',
        group: 'self-drive',
        subCategory: '4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '4 - 5 chỗ (Sedan hạng C)',
        fuel: 'Xăng',
        unit: '/ngày',
        originalPrice: 850000,
        salePrice: 750000,
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        desc: 'Kia Cerato 2020 số tự động (AT) thiết kế trẻ trung, khoang nội thất rộng rãi hạng C, cốp chứa hành lý lớn, vận hành êm ái.'
      },
      {
        id: 'sd-4-mazda3',
        name: 'XE MAZDA 3 2019',
        group: 'self-drive',
        subCategory: '4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '4 - 5 chỗ (Sedan hạng C)',
        fuel: 'Xăng SkyActiv',
        unit: '/ngày',
        originalPrice: 850000,
        salePrice: 750000,
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        desc: 'Mazda 3 2019 kiểu dáng sang trọng, cảm giác lái thể thao, trang bị đầy đủ camera lùi, màn hình giải trí, phù hợp công tác và du lịch.'
      },
      {
        id: 'sd-4-elantra',
        name: 'XE ELANTRA 2020 AT',
        group: 'self-drive',
        subCategory: '4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '4 - 5 chỗ (Sedan hạng C)',
        fuel: 'Xăng',
        unit: '/ngày',
        originalPrice: 850000,
        salePrice: 750000,
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        desc: 'Hyundai Elantra 2020 số tự động (AT) cách âm tốt, thân xe đầm chắc khi chạy đường trường Đà Nẵng – Huế – Quảng Nam.'
      },

      // --- THUÊ XE 5 CHỖ TỰ LÁI (Gầm cao SUV/CUV) ---
      {
        id: 'sd-5-peugeot3008',
        name: 'XE PEUGEOT 3008 2020',
        group: 'self-drive',
        subCategory: '5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '5 chỗ (SUV gầm cao)',
        fuel: 'Xăng Turbo',
        unit: '/ngày',
        originalPrice: 1200000,
        salePrice: 1050000,
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        desc: 'Peugeot 3008 2020 phong cách châu Âu đẳng cấp, khoang lái i-Cockpit hiện đại, gầm cao thoáng rộng, thích hợp gia đình và đối tác.'
      },
      {
        id: 'sd-5-cx5',
        name: 'XE CX5 2021',
        group: 'self-drive',
        subCategory: '5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '5 chỗ (SUV gầm cao)',
        fuel: 'Xăng SkyActiv',
        unit: '/ngày',
        originalPrice: 1150000,
        salePrice: 950000,
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        desc: 'Mazda CX-5 2021 gầm cao 5 chỗ rộng rãi, vận hành mạnh mẽ, an toàn cao trên các cung đường đèo Hải Vân, bán đảo Sơn Trà.'
      },
      {
        id: 'sd-5-cx3',
        name: 'XE MAZDA CX-3 2023',
        group: 'self-drive',
        subCategory: '5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '5 chỗ (SUV đô thị)',
        fuel: 'Xăng',
        unit: '/ngày',
        originalPrice: 950000,
        salePrice: 850000,
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        desc: 'Mazda CX-3 đời mới 2023 thiết kế gọn gàng, gầm cao linh hoạt trong phố, nội thất da cao cấp và tiết kiệm nhiên liệu.'
      },
      {
        id: 'sd-5-sonet',
        name: 'XE KIA SONET 2023',
        group: 'self-drive',
        subCategory: '5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '5 chỗ (SUV đô thị)',
        fuel: 'Xăng',
        unit: '/ngày',
        originalPrice: 900000,
        salePrice: 800000,
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        desc: 'Kia Sonet 2023 đời mới, gầm cao dễ quan sát, trang bị đầy đủ tiện nghi giải trí, rất được khách du lịch tự túc ưa chuộng.'
      },

      // --- THUÊ XE 7 CHỖ TỰ LÁI ---
      {
        id: 'sd-7-sedona',
        name: 'XE SEDONA 2019',
        group: 'self-drive',
        subCategory: '7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '7 chỗ (MPV cỡ lớn)',
        fuel: 'Dầu / Xăng',
        unit: '/ngày',
        originalPrice: 1400000,
        salePrice: 1200000,
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        desc: 'Kia Sedona 2019 dòng MPV 7 chỗ siêu rộng, cửa lùa điện tiện lợi, ghế ngồi thoải mái cho đại gia đình đi du lịch dài ngày.'
      },
      {
        id: 'sd-7-xpander',
        name: 'XE XPANDER 2022 AT',
        group: 'self-drive',
        subCategory: '7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '7 chỗ (MPV gia đình)',
        fuel: 'Xăng tiết kiệm',
        unit: '/ngày',
        originalPrice: 1000000,
        salePrice: 850000,
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        desc: 'Mitsubishi Xpander 2022 số tự động (AT) là lựa chọn số 1 cho gia đình 6–7 người nhờ không gian linh hoạt và chi phí thuê cực hợp lý.'
      },
      {
        id: 'sd-7-carnival',
        name: 'XE CARNIVAL 2022',
        group: 'self-drive',
        subCategory: '7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '7 chỗ (MPV hạng sang)',
        fuel: 'Dầu tiết kiệm',
        unit: '/ngày',
        originalPrice: 1800000,
        salePrice: 1550000,
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        desc: 'Kia Carnival 2022 sang trọng, hàng ghế thương gia cực êm, khoang hành lý rộng thênh thang, đẳng cấp cho gia đình và đón khách VIP.'
      },
      {
        id: 'sd-7-sorento',
        name: 'XE KIA SORENTO 2021',
        group: 'self-drive',
        subCategory: '7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'Số tự động',
        seats: '7 chỗ (SUV cao cấp)',
        fuel: 'Dầu / Xăng',
        unit: '/ngày',
        originalPrice: 1450000,
        salePrice: 1250000,
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        desc: 'Kia Sorento 2021 SUV 7 chỗ thế hệ mới, ngoại hình bề thế, nhiều công nghệ hỗ trợ lái an toàn trên mọi cung đường.'
      },

      // --- THUÊ XE ĐIỆN (VinFast VF5, VF6, VF7, VF8...) ---
      {
        id: 'sd-ev-vf5',
        name: 'Vinfast VF5',
        group: 'self-drive',
        subCategory: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'Xe điện',
        seats: '5 chỗ (SUV điện đô thị)',
        fuel: 'Thuần điện (Tiết kiệm tối đa)',
        unit: '/ngày',
        originalPrice: 800000,
        salePrice: 700000,
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        desc: 'VinFast VF5 Plus vận hành êm ái không tiếng ồn, tiết kiệm tối đa chi phí di chuyển, hệ thống trạm sạc phủ kín Đà Nẵng – Hội An.'
      },
      {
        id: 'sd-ev-vf6',
        name: 'Vinfast VF6',
        group: 'self-drive',
        subCategory: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'Xe điện',
        seats: '5 chỗ (SUV điện hạng B)',
        fuel: 'Thuần điện',
        unit: '/ngày',
        originalPrice: 1050000,
        salePrice: 900000,
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        desc: 'VinFast VF6 thiết kế hiện đại, tăng tốc mượt mà, màn hình trung tâm lớn thông minh, phù hợp cho gia đình trẻ du lịch miền Trung.'
      },
      {
        id: 'sd-ev-vf7',
        name: 'Vinfast VF7',
        group: 'self-drive',
        subCategory: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'Xe điện',
        seats: '5 chỗ (SUV điện hạng C)',
        fuel: 'Thuần điện',
        unit: '/ngày',
        originalPrice: 1350000,
        salePrice: 1150000,
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        desc: 'VinFast VF7 sở hữu thiết kế thể thao ấn tượng, không gian nội thất rộng rãi cao cấp, khả năng vận hành mạnh mẽ và êm ái vượt trội.'
      },

      // --- THUÊ XE CÓ TÀI XẾ ---
      {
        id: 'ct-4cho',
        name: 'Thuê xe 4 chỗ có tài',
        group: 'with-driver',
        subCategory: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Có tài xế riêng',
        seats: '4 chỗ đời mới',
        fuel: 'Trọn gói nhiên liệu',
        unit: '/ngày',
        originalPrice: 1100000,
        salePrice: 950000,
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        desc: 'Dịch vụ thuê xe 4 chỗ có tài xế lịch sự, rành đường Đà Nẵng – Hội An – Bà Nà – Huế, đưa đón tận nơi đúng giờ.'
      },
      {
        id: 'ct-7cho',
        name: 'Thuê xe 7 chỗ có tài',
        group: 'with-driver',
        subCategory: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Có tài xế riêng',
        seats: '7 chỗ rộng rãi',
        fuel: 'Trọn gói nhiên liệu',
        unit: '/ngày',
        originalPrice: 1350000,
        salePrice: 1150000,
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        desc: 'Xe 7 chỗ đời mới kèm tài xế tận tâm, phù hợp nhóm gia đình hoặc khách công tác cần di chuyển nhiều điểm trong ngày.'
      },
      {
        id: 'ct-16cho',
        name: 'Thuê xe 16 chỗ',
        group: 'with-driver',
        subCategory: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Có tài xế riêng',
        seats: '16 chỗ (Ford Transit / Solati)',
        fuel: 'Trọn gói nhiên liệu',
        unit: '/ngày',
        originalPrice: 1800000,
        salePrice: 1550000,
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        desc: 'Cho thuê xe 16 chỗ đời mới máy lạnh mát sâu, ghế ngả êm ái, thích hợp cho đoàn du lịch, teambuilding và công ty.'
      },
      {
        id: 'ct-29cho',
        name: 'Thuê xe 29 chỗ',
        group: 'with-driver',
        subCategory: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Có tài xế riêng',
        seats: '29 chỗ (Thaco / Universe Mini)',
        fuel: 'Trọn gói nhiên liệu',
        unit: '/ngày',
        originalPrice: 2800000,
        salePrice: 2450000,
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        desc: 'Xe du lịch 29 chỗ khoang hành lý lớn, bầu hơi êm ái, phục vụ đoàn khách công ty, trường học, tour tham quan miền Trung.'
      },
      {
        id: 'ct-limousine',
        name: 'Thuê xe Limousine cao cấp',
        group: 'with-driver',
        subCategory: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Có tài xế riêng VIP',
        seats: '9 - 12 chỗ Limousine VIP',
        fuel: 'Trọn gói cao cấp',
        unit: '/ngày',
        originalPrice: 3200000,
        salePrice: 2800000,
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        desc: 'Xe Limousine hạng thương gia với ghế massage bọc da, wifi, cổng sạc USB, tivi giải trí, đẳng cấp cho khách VIP và gia đình.'
      },

      // --- DỊCH VỤ & TUYẾN ĐIỂM ---
      {
        id: 'dv-sanbay',
        name: 'Đưa đón sân bay Đà Nẵng',
        group: 'service',
        subCategory: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Xe riêng có tài',
        seats: '4 - 7 - 16 chỗ',
        fuel: 'Trọn gói đón tận cửa',
        unit: '/lượt',
        originalPrice: 250000,
        salePrice: 200000,
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        desc: 'Dịch vụ xe riêng đưa đón sân bay quốc tế Đà Nẵng về khách sạn trung tâm, biển Mỹ Khê, Hòa Khánh, Hội An. Theo dõi giờ bay, không lo chờ đợi.'
      },
      {
        id: 'dv-hoian',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        group: 'service',
        subCategory: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Xe riêng 1 chiều / Khứ hồi',
        seats: '4 - 7 - 16 chỗ',
        fuel: 'Trọn gói tuyến điểm',
        unit: '/lượt',
        originalPrice: 450000,
        salePrice: 350000,
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        desc: 'Xe đưa đón tuyến Đà Nẵng – Phố cổ Hội An – Cảng Cửa Đại đi Cù Lao Chàm linh hoạt giờ giấc, hỗ trợ ghé Ngũ Hành Sơn, Rừng Dừa Bảy Mẫu.'
      },
      {
        id: 'dv-bana',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        group: 'service',
        subCategory: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Xe riêng khứ hồi trong ngày',
        seats: '4 - 7 - 16 chỗ',
        fuel: 'Đã gồm phí chờ đợi',
        unit: '/khứ hồi',
        originalPrice: 750000,
        salePrice: 600000,
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        desc: 'Xe riêng đón tận khách sạn Đà Nẵng đi khu du lịch Bà Nà Hills hoặc Công viên Suối Khoáng Nóng Núi Thần Tài, tài xế chờ đón về tận nơi.'
      },
      {
        id: 'dv-hue',
        name: 'Thuê xe đi Huế – Lăng Cô',
        group: 'service',
        subCategory: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Xe riêng tham quan trọn ngày',
        seats: '4 - 7 - 16 chỗ',
        fuel: 'Trọn gói cầu đường',
        unit: '/khứ hồi',
        originalPrice: 1400000,
        salePrice: 1200000,
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        desc: 'Hành trình Đà Nẵng – Đèo Hải Vân – Vịnh Lăng Cô – Đầm Lập An – Đại Nội Huế – Chùa Thiên Mụ thoải mái, dừng chụp ảnh theo yêu cầu.'
      },
      {
        id: 'dv-cuoi',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        group: 'service',
        subCategory: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Xe hoa & Xe đưa rước họ',
        seats: '4 chỗ sang trọng & 16 - 29 chỗ',
        fuel: 'Hỗ trợ trang trí xe hoa',
        unit: '/gói',
        originalPrice: 1800000,
        salePrice: 1500000,
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        desc: 'Cung cấp xe hoa đời mới sang trọng cùng dàn xe 7 – 16 – 29 chỗ đưa đón hai họ và phục vụ hội nghị, sự kiện doanh nghiệp tại Đà Nẵng.'
      },
      {
        id: 'dv-thang',
        name: 'Thuê xe theo tháng',
        group: 'service',
        subCategory: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Tự lái hoặc Có tài theo tháng',
        seats: '4 - 7 - 16 chỗ',
        fuel: 'Hợp đồng linh hoạt & Xuất VAT',
        unit: '/tháng',
        originalPrice: 15000000,
        salePrice: 13500000,
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        desc: 'Giải pháp thuê xe dài hạn theo tháng cho cá nhân, chuyên gia và doanh nghiệp tại Đà Nẵng với chiết khấu hấp dẫn, bảo dưỡng trọn gói.'
      }
    ];

    /* =====================================================================
       DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
    ===================================================================== */
    const NEWS_POSTS = [
      {
        id: 'news-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng nhanh gọn, tiết kiệm chi phí',
        date: '15/12/2026',
        category: 'Kinh nghiệm',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Chuẩn bị giấy tờ gì khi nhận xe tự lái tại Đà Nẵng? Cách kiểm tra xe và những lưu ý giúp chuyến đi trọn vẹn.',
        content: 'Khi thuê xe tự lái tại CÔNG TY TNHH TN TRAVELBUS, quý khách chỉ cần chuẩn bị CCCD gắn chip và Giấy phép lái xe hợp lệ. Trước khi nhận xe, nhân viên sẽ cùng quý khách kiểm tra ngoại thất, mức nhiên liệu và bàn giao biên bản rõ ràng. Đặc biệt, công ty hỗ trợ giao xe tận sân bay Đà Nẵng giúp tiết kiệm tối đa thời gian.'
      },
      {
        id: 'news-2',
        title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 du lịch Hội An – Bà Nà',
        date: '10/12/2026',
        category: 'Xe điện VinFast',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Xe điện VinFast đang trở thành xu hướng được yêu thích nhờ vận hành siêu êm và mạng lưới trạm sạc phủ khắp miền Trung.',
        content: 'Các dòng xe điện VinFast VF5, VF6 và VF7 tại TN Travelbus luôn được sạc đầy pin trước khi bàn giao. Với khả năng cách âm tốt, tăng tốc mượt mà và chi phí vận hành tối ưu, xe điện là lựa chọn hoàn hảo cho hành trình khám phá bán đảo Sơn Trà, Hội An và Bà Nà Hills.'
      },
      {
        id: 'news-3',
        title: 'Gợi ý lịch trình thuê xe đi Đà Nẵng – Huế – Lăng Cô trọn vẹn 1 ngày',
        date: '04/12/2026',
        category: 'Tuyến điểm',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        excerpt: 'Khám phá cung đường đèo Hải Vân hùng vĩ, vịnh Lăng Cô thơ mộng và quần thể di tích Cố đô Huế bằng xe riêng tiện nghi.',
        content: 'Xuất phát từ Đà Nẵng lúc 7h30 sáng, xe riêng có tài xế của TN Travelbus đưa quý khách chinh phục đèo Hải Vân, dừng check-in Đầm Lập An và Vịnh Lăng Cô. Buổi trưa thưởng thức đặc sản Huế, buổi chiều tham quan Đại Nội, Chùa Thiên Mụ và Lăng Khải Định trước khi trở về Đà Nẵng lúc 18h00.'
      },
      {
        id: 'news-4',
        title: 'Dịch vụ đưa đón sân bay Đà Nẵng 24/7: Đón đúng giờ, giá trọn gói',
        date: '28/11/2026',
        category: 'Dịch vụ',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        excerpt: 'Không lo chờ taxi hay tăng giá giờ cao điểm với dịch vụ xe riêng đưa đón sân bay Đà Nẵng chuyên nghiệp của TN Travelbus.',
        content: 'Ngay khi hạ cánh xuống sân bay quốc tế Đà Nẵng, tài xế TN Travelbus đã sẵn sàng đón quý khách tại sảnh với biển tên rõ ràng. Giá cước trọn gói chỉ từ 200.000đ/lượt, cam kết xe đời mới sạch sẽ, hỗ trợ khuân vác hành lý tận tình.'
      }
    ];

    /* =====================================================================
       TRẠNG THÁI ỨNG DỤNG (GIỎ HÀNG, TAB LỌC, BANNER)
    ===================================================================== */
    let currentSelfDriveTab = 'all';
    let currentTransmission = 'all';
    let cart = [];

    /** Tạo HTML cho 1 thẻ sản phẩm chuẩn Flatsome */
    function createProductCardHTML(product) {
      const discount = calcDiscountPercent(product.originalPrice, product.salePrice);
      return `
        <article id="card-${product.id}" class="flatsome-product-card group">
          <div class="relative overflow-hidden bg-slate-100 cursor-pointer" onclick="openProductDetail('${product.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveImg(product.driveId, 'w800')}"
              alt="${product.name}"
              loading="lazy"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '${product.driveId}', '${product.name}')"
              class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>

          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-2">
            <div class="space-y-1">
              <div class="text-[10px] sm:text-[11px] uppercase tracking-wide text-slate-400 font-medium leading-tight">
                ${product.categoryLabel}
              </div>
              <h3
                onclick="openProductDetail('${product.id}')"
                class="flatsome-product-title cursor-pointer hover:text-brand-primary transition"
              >
                ${product.name}
              </h3>
            </div>

            <div class="space-y-2 pt-1">
              <!-- Giá gốc gạch ngang & giá khuyến mãi chuẩn Flatsome -->
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 leading-tight">
                <span class="text-[11px] sm:text-xs text-slate-400 line-through">${formatVND(product.originalPrice)}</span>
                <span class="text-[13px] sm:text-sm font-extrabold text-brand-sale">${formatVND(product.salePrice)}<span class="text-[10px] font-medium text-slate-500">${product.unit}</span></span>
              </div>

              <div class="grid grid-cols-2 gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${product.id}')"
                  class="py-1.5 px-1.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold transition flex items-center justify-center gap-1"
                >
                  <i class="fa-solid fa-cart-plus text-[10px]"></i>
                  <span>Đặt xe</span>
                </button>
                <button
                  type="button"
                  onclick="openProductDetail('${product.id}')"
                  class="py-1.5 px-1.5 rounded-lg bg-slate-100 hover:bg-brand-light text-slate-700 hover:text-brand-primary text-[11px] font-semibold transition"
                >
                  Chi tiết
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    /** Hiển thị khu vực Thuê xe tự lái theo tab đang chọn */
    function renderSelfDriveSection() {
      const container = document.getElementById('self-drive-container');
      const transBar = document.getElementById('transmission-filter-bar');
      const allSelfDrive = PRODUCTS.filter(p => p.group === 'self-drive');

      if (currentSelfDriveTab === 'so-san-tu-dong') {
        transBar.classList.remove('hidden');
      } else {
        transBar.classList.add('hidden');
      }

      if (currentSelfDriveTab === 'all') {
        // Nhóm rõ từng danh mục con chuẩn UX Builder
        const subGroups = [
          { key: '4-cho', title: 'Thuê xe 4 chỗ tự lái' },
          { key: '5-cho', title: 'Thuê xe 5 chỗ tự lái' },
          { key: '7-cho', title: 'Thuê xe 7 chỗ tự lái' },
          { key: 'xe-dien', title: 'Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)' }
        ];

        container.innerHTML = subGroups.map(sg => {
          const items = allSelfDrive.filter(p => p.subCategory === sg.key);
          return `
            <div class="space-y-3">
              <div class="flex items-center justify-between border-l-4 border-brand-accent pl-2.5">
                <h3 class="text-xs sm:text-sm font-bold text-slate-800 uppercase">${sg.title}</h3>
                <button type="button" onclick="selectSelfDriveTab('${sg.key}')" class="text-[11px] font-semibold text-brand-primary hover:underline">Xem nhóm này</button>
              </div>
              <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                ${items.map(createProductCardHTML).join('')}
              </div>
            </div>
          `;
        }).join('');
      } else if (currentSelfDriveTab === 'so-san-tu-dong') {
        let filtered = allSelfDrive;
        if (currentTransmission === 'Số tự động') {
          filtered = allSelfDrive.filter(p => p.transmission === 'Số tự động');
        } else if (currentTransmission === 'Xe điện') {
          filtered = allSelfDrive.filter(p => p.transmission === 'Xe điện');
        } else if (currentTransmission === 'Số sàn') {
          container.innerHTML = `
            <div class="bg-white rounded-xl border border-slate-200 p-5 text-center space-y-2.5">
              <p class="text-sm font-bold text-brand-primary">Dòng xe số sàn (MT) - Vios MT, Accent MT, Xpander MT, Innova MT</p>
              <p class="text-xs text-slate-600 max-w-xl mx-auto">CÔNG TY TNHH TN TRAVELBUS có sẵn xe số sàn 4 chỗ và 7 chỗ giá cực tốt từ 550.000đ/ngày. Quý khách vui lòng nhắn Zalo hoặc gọi Hotline 0935.507.772 để kiểm tra xe trống nhanh nhất.</p>
              <a href="#form-bao-gia" onclick="prefillQuote('Thuê xe số sàn tự lái')" class="inline-block px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold">Yêu cầu giữ xe số sàn</a>
            </div>
          `;
          return;
        }
        container.innerHTML = `
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
            ${filtered.map(createProductCardHTML).join('')}
          </div>
        `;
      } else {
        const filtered = allSelfDrive.filter(p => p.subCategory === currentSelfDriveTab);
        container.innerHTML = `
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
            ${filtered.map(createProductCardHTML).join('')}
          </div>
        `;
      }
    }

    function selectSelfDriveTab(tabKey) {
      currentSelfDriveTab = tabKey;
      currentTransmission = 'all';
      document.querySelectorAll('.sd-tab-btn').forEach(btn => {
        if (btn.dataset.tab === tabKey) {
          btn.className = 'sd-tab-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-primary text-white transition';
        } else {
          btn.className = 'sd-tab-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition';
        }
      });
      renderSelfDriveSection();
    }

    function filterTransmission(type) {
      currentTransmission = type;
      document.querySelectorAll('.trans-btn').forEach(btn => {
        const match = (type === 'all' && btn.textContent.includes('Tất cả')) ||
                      (type !== 'all' && btn.textContent.includes(type.replace('Xe điện', 'Xe Điện')));
        btn.className = match
          ? 'trans-btn px-3 py-1 rounded-md text-xs font-semibold bg-brand-primary text-white'
          : 'trans-btn px-3 py-1 rounded-md text-xs font-semibold bg-white text-slate-700 border border-slate-200';
      });
      renderSelfDriveSection();
    }

    /** Hiển thị mục Thuê xe có tài xế & Dịch vụ Tuyến điểm */
    function renderOtherSections() {
      const driverItems = PRODUCTS.filter(p => p.group === 'with-driver');
      const serviceItems = PRODUCTS.filter(p => p.group === 'service');

      document.getElementById('with-driver-grid').innerHTML = driverItems.map(createProductCardHTML).join('');
      document.getElementById('services-routes-grid').innerHTML = serviceItems.map(createProductCardHTML).join('');
    }

    /** Hiển thị mục Tin tức trang chủ */
    function renderNewsSection() {
      document.getElementById('news-grid').innerHTML = NEWS_POSTS.map(post => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="overflow-hidden cursor-pointer bg-slate-100" onclick="openNewsDetail('${post.id}')">
            <img
              src="${driveImg(post.driveId, 'w600')}"
              alt="${post.title}"
              loading="lazy"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '${post.driveId}', 'TIN TỨC')"
              class="w-full aspect-[16/10] object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3.5 flex-1 flex flex-col justify-between space-y-2.5">
            <div class="space-y-1.5">
              <div class="flex items-center justify-between text-[11px] text-slate-400">
                <span class="font-semibold text-brand-primary">${post.category}</span>
                <span>${post.date}</span>
              </div>
              <h3 onclick="openNewsDetail('${post.id}')" class="text-[13px] font-bold text-slate-800 hover:text-brand-primary cursor-pointer leading-snug">
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed line-clamp-3">${post.excerpt}</p>
            </div>
            <button type="button" onclick="openNewsDetail('${post.id}')" class="text-left text-xs font-bold text-brand-accent hover:text-brand-primary transition">
              Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px] ml-1"></i>
            </button>
          </div>
        </article>
      `).join('');
    }

    /** Làm nổi bật nhanh sản phẩm khi bấm từ menu con */
    function highlightProduct(productId) {
      setTimeout(() => {
        const el = document.getElementById('card-' + productId);
        if (el) {
          el.scrollIntoView({ behavior: 'smooth', block: 'center' });
          el.classList.add('ring-2', 'ring-brand-accent');
          setTimeout(() => el.classList.remove('ring-2', 'ring-brand-accent'), 2200);
        }
      }, 200);
    }

    /** Điền sẵn dịch vụ vào form báo giá */
    function prefillQuote(serviceText) {
      const noteEl = document.getElementById('q-note');
      if (noteEl) {
        noteEl.value = 'Tôi cần nhận báo giá dịch vụ: ' + serviceText;
      }
      const nameEl = document.getElementById('q-name');
      if (nameEl) {
        setTimeout(() => nameEl.focus(), 350);
      }
    }

    /* =====================================================================
       MODAL CHI TIẾT SẢN PHẨM & TIN TỨC
    ===================================================================== */
    function openProductDetail(productId) {
      const p = PRODUCTS.find(item => item.id === productId);
      if (!p) return;
      const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
      const modal = document.getElementById('detail-modal');
      const body = document.getElementById('detail-modal-body');

      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
          <div class="relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveImg(p.driveId, 'w1000')}"
              alt="${p.name}"
              referrerpolicy="no-referrer"
              onerror="handleDriveFallback(this, '${p.driveId}', '${p.name}')"
              class="w-full aspect-[4/3] object-cover"
            />
          </div>
          <div class="space-y-3">
            <div class="text-[11px] font-semibold uppercase text-brand-primary">${p.categoryLabel}</div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900 leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-xs text-slate-400 line-through">${formatVND(p.originalPrice)}</span>
              <span class="text-lg font-extrabold text-brand-sale">${formatVND(p.salePrice)}<span class="text-xs font-medium text-slate-500">${p.unit}</span></span>
            </div>
            <ul class="text-xs text-slate-600 space-y-1.5 bg-slate-50 p-3 rounded-lg border border-slate-200">
              <li><strong>Số chỗ / Loại xe:</strong> ${p.seats}</li>
              <li><strong>Hộp số / Hình thức:</strong> ${p.transmission}</li>
              <li><strong>Nhiên liệu / Gói:</strong> ${p.fuel}</li>
              <li><strong>Giao nhận xe:</strong> Tận nơi tại Đà Nẵng &amp; Sân bay</li>
            </ul>
            <p class="text-xs text-slate-600 leading-relaxed">${p.desc}</p>
            <div class="flex flex-wrap gap-2 pt-1">
              <button
                type="button"
                onclick="addToCart('${p.id}'); closeDetailModal();"
                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition"
              >
                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ đặt xe
              </button>
              <a
                href="https://zalo.me/0935507772"
                target="_blank"
                rel="noopener noreferrer"
                class="py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-[#0054D1] text-white text-xs font-bold transition"
              >
                Chat Zalo
              </a>
            </div>
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openNewsDetail(postId) {
      const post = NEWS_POSTS.find(item => item.id === postId);
      if (!post) return;
      const modal = document.getElementById('detail-modal');
      const body = document.getElementById('detail-modal-body');

      body.innerHTML = `
        <div class="space-y-3">
          <div class="text-xs font-semibold text-brand-primary">${post.category} • ${post.date}</div>
          <h3 class="text-base sm:text-xl font-extrabold text-slate-900 leading-snug">${post.title}</h3>
          <img
            src="${driveImg(post.driveId, 'w1000')}"
            alt="${post.title}"
            referrerpolicy="no-referrer"
            onerror="handleDriveFallback(this, '${post.driveId}', 'TN TRAVELBUS')"
            class="w-full max-h-72 object-cover rounded-xl border border-slate-200"
          />
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</p>
          <div class="bg-brand-light rounded-lg p-3 text-xs text-brand-dark flex flex-wrap items-center justify-between gap-2">
            <span>Cần tư vấn đặt xe nhanh? Gọi <strong>0935.507.772</strong></span>
            <a href="#form-bao-gia" onclick="closeDetailModal()" class="px-3 py-1.5 rounded-lg bg-brand-accent text-white font-bold">Nhận báo giá</a>
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* =====================================================================
       GIỎ HÀNG ĐẶT XE
    ===================================================================== */
    function showToast(message) {
      const box = document.getElementById('toast-box');
      box.textContent = message;
      box.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2600);
    }

    function addToCart(productId) {
      const product = PRODUCTS.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + product.name + '" vào giỏ đặt xe');
    }

    function changeCartQty(productId, delta) {
      const item = cart.find(i => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.id !== productId);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const countEl = document.getElementById('cart-count-badge');
      const listEl = document.getElementById('cart-items-list');
      const totalEl = document.getElementById('cart-total-price');

      const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + (i.salePrice * i.qty), 0);

      countEl.textContent = totalCount;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-slate-400 space-y-2">
            <i class="fa-solid fa-car-side text-3xl text-slate-300"></i>
            <p class="text-xs">Chưa có xe hoặc dịch vụ nào trong giỏ.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="${driveImg(item.driveId, 'w300')}"
            alt="${item.name}"
            referrerpolicy="no-referrer"
            onerror="handleDriveFallback(this, '${item.driveId}', '${item.name}')"
            class="w-16 h-12 object-cover rounded shrink-0"
          />
          <div class="flex-1 min-w-0 space-y-1">
            <div class="font-bold text-slate-800 leading-tight">${item.name}</div>
            <div class="text-brand-sale font-bold">${formatVND(item.salePrice)}<span class="text-[10px] text-slate-400 font-normal">${item.unit}</span></div>
            <div class="flex items-center gap-2 pt-0.5">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 font-bold">-</button>
              <span class="font-semibold text-slate-700">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 font-bold">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    /* =====================================================================
       BANNER TỰ TRƯỢT 3 GIÂY (3000ms)
    ===================================================================== */
    let currentSlide = 0;
    let bannerTimer = null;

    function showBannerSlide(index) {
      const slides = document.querySelectorAll('.banner-slide');
      const dots = document.querySelectorAll('.banner-dot');
      if (!slides.length) return;

      currentSlide = (index + slides.length) % slides.length;

      slides.forEach((s, i) => {
        s.classList.toggle('active', i === currentSlide);
      });

      dots.forEach((d, i) => {
        if (i === currentSlide) {
          d.classList.remove('w-2.5', 'bg-white/50');
          d.classList.add('w-6', 'bg-amber-400');
        } else {
          d.classList.remove('w-6', 'bg-amber-400');
          d.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function startBannerAutoSlide() {
      clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        showBannerSlide(currentSlide + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    /* =====================================================================
       KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
    ===================================================================== */
    window.addEventListener('DOMContentLoaded', function () {
      renderSelfDriveSection();
      renderOtherSections();
      renderNewsSection();
      updateCartUI();
      startBannerAutoSlide();

      // Điều khiển banner
      document.getElementById('banner-prev').addEventListener('click', () => {
        showBannerSlide(currentSlide - 1);
        startBannerAutoSlide();
      });
      document.getElementById('banner-next').addEventListener('click', () => {
        showBannerSlide(currentSlide + 1);
        startBannerAutoSlide();
      });
      document.querySelectorAll('.banner-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          showBannerSlide(parseInt(dot.dataset.slide, 10));
          startBannerAutoSlide();
        });
      });

      // Menu điện thoại
      const mobileDrawer = document.getElementById('mobile-drawer');
      const mobileOverlay = document.getElementById('mobile-drawer-overlay');
      function openMobileMenu() {
        mobileOverlay.classList.remove('hidden');
        setTimeout(() => mobileOverlay.classList.remove('opacity-0'), 10);
        mobileDrawer.classList.remove('-translate-x-full');
      }
      function closeMobileMenu() {
        mobileOverlay.classList.add('opacity-0');
        mobileDrawer.classList.add('-translate-x-full');
        setTimeout(() => mobileOverlay.classList.add('hidden'), 250);
      }
      document.getElementById('mobile-menu-open').addEventListener('click', openMobileMenu);
      document.getElementById('mobile-menu-close').addEventListener('click', closeMobileMenu);
      mobileOverlay.addEventListener('click', closeMobileMenu);
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', closeMobileMenu);
      });

      // Accordion danh mục con trên điện thoại
      document.querySelectorAll('.accordion-toggle').forEach(btn => {
        btn.addEventListener('click', () => {
          const content = btn.nextElementSibling;
          const icon = btn.querySelector('i');
          content.classList.toggle('hidden');
          icon.classList.toggle('rotate-180');
        });
      });

      // Giỏ hàng
      document.getElementById('cart-open-btn').addEventListener('click', openCartDrawer);
      document.getElementById('cart-close-btn').addEventListener('click', closeCartDrawer);
      document.getElementById('cart-overlay').addEventListener('click', closeCartDrawer);
      document.getElementById('cart-checkout-btn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Giỏ đặt xe đang trống, vui lòng chọn xe trước.');
          return;
        }
        const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
        closeCartDrawer();
        prefillQuote(summary);
        document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      });

      // Đóng modal chi tiết
      document.getElementById('detail-modal-close').addEventListener('click', closeDetailModal);
      document.getElementById('detail-modal').addEventListener('click', (e) => {
        if (e.target.id === 'detail-modal') closeDetailModal();
      });

      // Tìm kiếm sản phẩm
      const searchForm = document.getElementById('header-search-form');
      const searchInput = document.getElementById('header-search-input');
      const searchSection = document.getElementById('search-results-section');
      const searchGrid = document.getElementById('search-results-grid');
      const searchTitle = document.getElementById('search-results-title');

      function executeSearch(keyword) {
        const q = keyword.trim().toLowerCase();
        if (!q) {
          searchSection.classList.add('hidden');
          return;
        }
        const matches = PRODUCTS.filter(p =>
          p.name.toLowerCase().includes(q) ||
          p.categoryLabel.toLowerCase().includes(q) ||
          p.desc.toLowerCase().includes(q)
        );
        searchTitle.textContent = `Kết quả tìm kiếm cho "${keyword}" (${matches.length} xe/dịch vụ)`;
        searchGrid.innerHTML = matches.length
          ? matches.map(createProductCardHTML).join('')
          : '<p class="col-span-full text-xs text-slate-500 py-4 text-center">Không tìm thấy dòng xe phù hợp. Vui lòng gọi 0935.507.772 để được hỗ trợ ngay.</p>';
        searchSection.classList.remove('hidden');
        searchSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }

      searchForm.addEventListener('submit', (e) => {
        e.preventDefault();
        executeSearch(searchInput.value);
      });

      document.getElementById('clear-search-btn').addEventListener('click', () => {
        searchInput.value = '';
        searchSection.classList.add('hidden');
      });

      // Xử lý Form yêu cầu báo giá (không dùng alert)
      document.getElementById('quote-request-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('q-name').value.trim();
        const phone = document.getElementById('q-phone').value.trim();
        const service = document.getElementById('q-service').value;
        const feedback = document.getElementById('quote-feedback');

        if (!name || !phone) {
          feedback.className = 'rounded-lg p-3 text-xs font-medium bg-red-50 text-red-700 border border-red-200';
          feedback.textContent = 'Vui lòng nhập đầy đủ họ tên và số điện thoại/Zalo để nhận báo giá.';
          return;
        }

        feedback.className = 'rounded-lg p-3 text-xs font-medium bg-emerald-50 text-emerald-800 border border-emerald-200';
        feedback.innerHTML = `Cảm ơn anh/chị <strong>${name}</strong>! Yêu cầu báo giá <strong>${service}</strong> đã được ghi nhận. Bộ phận tư vấn <strong>CÔNG TY TNHH TN TRAVELBUS (0935.507.772)</strong> sẽ liên hệ lại số <strong>${phone}</strong> trong ít phút.`;
        e.target.reset();
        showToast('Đã gửi yêu cầu báo giá thành công!');
      });

      // Nút cuộn lên đầu trang
      const scrollTopBtn = document.getElementById('scroll-top-btn');
      window.addEventListener('scroll', () => {
        if (window.scrollY > 360) {
          scrollTopBtn.classList.remove('hidden');
        } else {
          scrollTopBtn.classList.add('hidden');
        }
      });
      scrollTopBtn.addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    });
  </script>
</body>
</html>
