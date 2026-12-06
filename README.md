<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gara Ô Tô Hồng Trung Tín | Sửa Chữa & Bảo Dưỡng Ô Tô Đà Nẵng - hongtrungtin.com</title>
    <meta name="description" content="Gara ô tô Hồng Trung Tín - 87-89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện lạnh ô tô và cứu hộ 24/7. Hotline: 0905.268.544.">

    <!-- Ảnh thumbnail là logo trang web khi chia sẻ link qua Zalo / Facebook / Messenger -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://hongtrungtin.com/">
    <meta property="og:site_name" content="Gara Ô Tô Hồng Trung Tín">
    <meta property="og:title" content="Gara Ô Tô Hồng Trung Tín | Bảo Dưỡng & Sửa Chữa Ô Tô Uy Tín Đà Nẵng">
    <meta property="og:description" content="87 - 89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng. Hotline/Zalo: 0905.268.544. Bảo dưỡng định kỳ, Động cơ - Hộp số, Gầm - Lái - Phanh, Điện - Điện lạnh, Cứu hộ 24/7.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Gara Ô Tô Hồng Trung Tín - hongtrungtin.com">
    <meta name="twitter:description" content="Trung tâm sửa chữa, bảo dưỡng ô tô và cứu hộ 24/7 tại Cẩm Lệ, Đà Nẵng.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL&sz=w256">

    <!-- Font Inter chuẩn sắc nét cho tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        /* Tông màu đồng bộ theo nhận diện logo Gara Ô Tô Hồng Trung Tín */
                        brand: {
                            DEFAULT: '#C61D23',
                            dark: '#9E1419',
                            light: '#FEF2F2',
                            navy: '#131F33',
                            navyLight: '#1E2E47',
                            slate: '#475569'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang và chống lệch phải tuyệt đối trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #FFFFFF;
            color: #1E293B;
            -webkit-font-smoothing: antialiased;
        }

        /* Khung chuẩn Flatsome: 98% chiều ngang màn hình trên máy tính, tối ưu trên điện thoại */
        .flatsome-container {
            width: 96%;
            max-width: 96%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .flatsome-container {
                width: 98%;
                max-width: 98%;
            }
        }

        /* Banner tự trượt: chuẩn tỷ lệ 300x250 trên điện thoại và 1920x1000 trên máy tính */
        .hero-slider-frame {
            position: relative;
            width: 100%;
            overflow: hidden;
            border-radius: 12px;
            background-color: #131F33;
            /* Điện thoại: đúng tỷ lệ 300 × 250 px */
            aspect-ratio: 300 / 250;
        }
        @media (min-width: 768px) {
            .hero-slider-frame {
                /* Máy tính & màn hình rộng: đúng tỷ lệ 1920 × 1000 px */
                aspect-ratio: 1920 / 1000;
            }
        }

        .hero-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .hero-slide-item {
            position: relative;
            min-width: 100%;
            width: 100%;
            height: 100%;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* Vùng an toàn cho chữ nằm hoàn toàn trong banner, cách xa viền ở cả mobile 300x250 & desktop 1920x1000 */
        .banner-safe-content {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;
            padding: 20px 36px 30px 36px;
        }
        @media (min-width: 640px) {
            .banner-safe-content {
                padding: 28px 56px 36px 56px;
            }
        }
        @media (min-width: 768px) {
            .banner-safe-content {
                padding: 40px 80px;
            }
        }
        @media (min-width: 1280px) {
            .banner-safe-content {
                padding: 64px 120px;
            }
        }

        /* Dropdown menu chuẩn Flatsome mượt mà trên desktop */
        .nav-dropdown-parent:hover .nav-dropdown-menu,
        .nav-dropdown-parent:focus-within .nav-dropdown-menu {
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

        /* Thanh cuộn ẩn gọn cho thanh danh mục di động nếu màn hình siêu nhỏ */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(198, 29, 35, 0.45); }
            50% { box-shadow: 0 0 0 10px rgba(198, 29, 35, 0); }
        }
        .hotline-pulse {
            animation: softPulse 2.2s infinite;
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- ==================== HEADER CHUẨN FLATSOME (KHÔNG CÓ THANH UX BUILDER, KHÔNG CÓ NÚT GỌI NGAY) ==================== -->
    <header id="top" class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
        <!-- Hàng 1: Logo nhỏ gọn + Thanh tìm kiếm -->
        <div class="flatsome-container py-2.5 flex items-center justify-between gap-3">
            <!-- Logo Gara Ô Tô Hồng Trung Tín chỉnh nhỏ gọn -->
            <a href="#trang-chu" class="flex items-center gap-2.5 shrink-0 group">
                <img
                    src="https://drive.google.com/thumbnail?id=1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL&sz=w400"
                    alt="Logo Gara Ô Tô Hồng Trung Tín"
                    onerror="handleDriveFallback(this, '1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL', 'HTT')"
                    class="h-9 sm:h-10 md:h-11 w-auto max-w-[125px] object-contain rounded-md"
                >
                <div class="leading-tight">
                    <div class="text-[13px] sm:text-[15px] md:text-[16px] font-extrabold tracking-tight text-brand-navy group-hover:text-brand transition-colors">
                        GARA Ô TÔ HỒNG TRUNG TÍN
                    </div>
                    <div class="text-[10px] sm:text-[11px] font-medium text-slate-500">
                        hongtrungtin.com • 87-89 Phạm Hùng, Đà Nẵng
                    </div>
                </div>
            </a>

            <!-- Ô tìm kiếm ở hàng trên (Desktop & Tablet) -->
            <form id="headerSearchForm" class="hidden md:flex items-center flex-1 max-w-md lg:max-w-lg ml-auto">
                <div class="relative w-full flex items-center">
                    <input
                        id="searchInputDesktop"
                        type="text"
                        placeholder="Tìm dịch vụ bảo dưỡng, sửa động cơ, phanh, điện lạnh..."
                        class="w-full pl-4 pr-11 py-2 text-[13px] bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand focus:bg-white transition-colors"
                    >
                    <button
                        type="submit"
                        aria-label="Tìm kiếm"
                        class="absolute right-1.5 w-8 h-8 flex items-center justify-center rounded-md bg-brand text-white hover:bg-brand-dark transition-colors"
                    >
                        <i class="fa-solid fa-magnifying-glass text-xs"></i>
                    </button>
                </div>
            </form>

            <!-- Nút tìm kiếm nhanh + Nút mở menu trên điện thoại -->
            <div class="flex md:hidden items-center gap-1.5 shrink-0">
                <button
                    id="mobileSearchToggle"
                    type="button"
                    aria-label="Mở tìm kiếm"
                    class="w-9 h-9 flex items-center justify-center rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-100"
                >
                    <i class="fa-solid fa-magnifying-glass text-sm"></i>
                </button>
                <button
                    id="mobileMenuToggle"
                    type="button"
                    aria-label="Mở danh mục"
                    class="w-9 h-9 flex items-center justify-center rounded-lg bg-brand text-white hover:bg-brand-dark"
                >
                    <i class="fa-solid fa-bars text-sm"></i>
                </button>
            </div>
        </div>

        <!-- Thanh tìm kiếm thả xuống cho điện thoại -->
        <div id="mobileSearchBox" class="hidden md:hidden border-t border-slate-100 bg-slate-50 px-3 py-2.5">
            <form id="mobileSearchForm" class="flex items-center gap-2">
                <input
                    id="searchInputMobile"
                    type="text"
                    placeholder="Tìm dịch vụ sửa chữa, bảo dưỡng..."
                    class="flex-1 px-3 py-2 text-xs bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand"
                >
                <button type="submit" class="px-3.5 py-2 text-xs font-semibold bg-brand text-white rounded-lg shrink-0">
                    Tìm
                </button>
            </form>
        </div>

        <!-- Hàng 2: Thanh danh mục điều hướng trên máy tính (viết liền 1 hàng, chữ nhỏ gọn không xuống dòng) -->
        <nav class="hidden md:block bg-brand-navy border-t border-slate-800 w-full">
            <div class="flatsome-container flex items-center justify-between py-0">
                <ul class="flex items-center flex-nowrap gap-1 lg:gap-2 overflow-visible w-full">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold text-white hover:bg-brand transition-colors whitespace-nowrap rounded-sm">
                            Trang chủ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold text-slate-100 hover:bg-brand hover:text-white transition-colors whitespace-nowrap rounded-sm">
                            Giới thiệu
                        </a>
                    </li>
                    <!-- Danh mục có menu con thả xuống -->
                    <li class="relative nav-dropdown-parent shrink-0">
                        <a href="#dich-vu" class="flex items-center gap-1.5 px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold text-slate-100 hover:bg-brand hover:text-white transition-colors whitespace-nowrap rounded-sm">
                            <span>Dịch vụ sửa chữa</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white border border-slate-200 rounded-b-lg shadow-xl py-1.5 z-50">
                            <a href="#dich-vu" onclick="filterServices('bao-duong')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium transition-colors">
                                Bảo dưỡng định kỳ
                            </a>
                            <a href="#dich-vu" onclick="filterServices('dong-co')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium transition-colors">
                                Sửa chữa Động cơ – Hộp số
                            </a>
                            <a href="#dich-vu" onclick="filterServices('gam-lai')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium transition-colors">
                                Sửa chữa Hệ thống Gầm – Lái – Phanh
                            </a>
                            <a href="#dich-vu" onclick="filterServices('dien-lanh')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium transition-colors">
                                Điện – Điện lạnh ô tô
                            </a>
                            <a href="#dich-vu" onclick="filterServices('cuu-ho')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium transition-colors">
                                Cứu hộ ô tô 24/7
                            </a>
                        </div>
                    </li>
                    <li class="shrink-0">
                        <a href="#bang-gia" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold text-slate-100 hover:bg-brand hover:text-white transition-colors whitespace-nowrap rounded-sm">
                            Bảng giá
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#hinh-anh-gara" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold text-slate-100 hover:bg-brand hover:text-white transition-colors whitespace-nowrap rounded-sm">
                            Hình ảnh thực tế
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold text-slate-100 hover:bg-brand hover:text-white transition-colors whitespace-nowrap rounded-sm">
                            Tin tức
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block px-3 lg:px-4 py-2.5 text-[12px] lg:text-[13px] font-semibold text-slate-100 hover:bg-brand hover:text-white transition-colors whitespace-nowrap rounded-sm">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Menu danh mục thả xuống tối ưu cho điện thoại -->
        <div id="mobileMenuDrawer" class="hidden md:hidden bg-white border-t border-slate-200 shadow-lg max-h-[80vh] overflow-y-auto">
            <ul class="divide-y divide-slate-100 text-[13px] font-semibold text-slate-800">
                <li><a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Trang chủ</a></li>
                <li><a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Giới thiệu</a></li>
                <li class="bg-slate-50/70">
                    <button type="button" onclick="toggleMobileSubmenu()" class="w-full flex items-center justify-between px-4 py-3 text-left text-brand">
                        <span>Dịch vụ sửa chữa</span>
                        <i id="mobileSubmenuIcon" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                    </button>
                    <ul id="mobileSubmenu" class="pl-6 pr-4 pb-2 space-y-1 text-[12.5px] font-medium text-slate-600">
                        <li><a href="#dich-vu" onclick="filterServices('bao-duong'); closeMobileMenu()" class="block py-2 border-b border-slate-100">• Bảo dưỡng định kỳ</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('dong-co'); closeMobileMenu()" class="block py-2 border-b border-slate-100">• Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('gam-lai'); closeMobileMenu()" class="block py-2 border-b border-slate-100">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('dien-lanh'); closeMobileMenu()" class="block py-2 border-b border-slate-100">• Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cuu-ho'); closeMobileMenu()" class="block py-2">• Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </li>
                <li><a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Bảng giá</a></li>
                <li><a href="#hinh-anh-gara" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Hình ảnh thực tế tại Gara</a></li>
                <li><a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Tin tức</a></li>
                <li><a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Liên hệ</a></li>
            </ul>
        </div>
    </header>

    <main id="trang-chu" class="w-full">

        <!-- ==================== SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT (DESKTOP 1920x1000 | MOBILE 300x250) ==================== -->
        <section class="pt-3 pb-4 md:pt-4 md:pb-6 bg-white">
            <div class="flatsome-container">
                <div id="heroSlider" class="hero-slider-frame shadow-md border border-slate-200">
                    <div id="heroSlidesTrack" class="hero-slides-track">

                        <!-- BANNER 1 -->
                        <div class="hero-slide-item">
                            <img
                                src="https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&sz=w1600"
                                alt="Gara Ô Tô Hồng Trung Tín Đà Nẵng"
                                onerror="handleDriveFallback(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'GARA HONG TRUNG TIN')"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                            >
                            <!-- Lớp phủ tối chuyển sắc giúp chữ luôn rõ nét và nổi bật -->
                            <div class="absolute inset-0 bg-gradient-to-r from-brand-navy/92 via-brand-navy/75 to-brand-navy/35"></div>

                            <!-- Vùng nội dung cách xa viền ảnh, không bị thiếu chữ trên cả 300x250 & 1920x1000 -->
                            <div class="banner-safe-content">
                                <div class="max-w-[92%] sm:max-w-[82%] md:max-w-[66%] lg:max-w-[58%]">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-wider text-red-300 mb-1 md:mb-3">
                                        Gara Ô Tô Hồng Trung Tín • Đà Nẵng
                                    </p>
                                    <h1 class="text-[15px] sm:text-xl md:text-3xl lg:text-5xl font-extrabold text-white leading-tight mb-1.5 md:mb-4">
                                        Bảo Dưỡng & Sửa Chữa Ô Tô Chuyên Nghiệp
                                    </h1>
                                    <p class="text-[10.5px] sm:text-xs md:text-base lg:text-lg text-slate-200 leading-snug mb-3 md:mb-6">
                                        Chẩn đoán chính xác bằng máy chuyên dụng, phụ tùng chính hãng, báo giá minh bạch tại 87-89 Phạm Hùng, Cẩm Lệ.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="#bao-gia-form" class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[10.5px] sm:text-xs md:text-sm font-bold transition-colors">
                                            Đặt lịch & Nhận báo giá
                                        </a>
                                        <a href="#dich-vu" class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[10.5px] sm:text-xs md:text-sm font-semibold transition-colors">
                                            Xem dịch vụ
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="hero-slide-item">
                            <img
                                src="https://drive.google.com/thumbnail?id=1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu&sz=w1600"
                                alt="Cứu hộ ô tô 24/7 và đại tu động cơ Hồng Trung Tín"
                                onerror="handleDriveFallback(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'CUU HO & SUA CHUA 24/7')"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                            >
                            <div class="absolute inset-0 bg-gradient-to-r from-brand-navy/92 via-brand-navy/75 to-brand-navy/35"></div>

                            <div class="banner-safe-content">
                                <div class="max-w-[92%] sm:max-w-[82%] md:max-w-[66%] lg:max-w-[58%]">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-wider text-red-300 mb-1 md:mb-3">
                                        Hỗ Trợ Nhanh Chóng • Phục Vụ Tận Tâm
                                    </p>
                                    <h2 class="text-[15px] sm:text-xl md:text-3xl lg:text-5xl font-extrabold text-white leading-tight mb-1.5 md:mb-4">
                                        Đại Tu Máy, Gầm, Điện Lạnh & Cứu Hộ 24/7
                                    </h2>
                                    <p class="text-[10.5px] sm:text-xs md:text-base lg:text-lg text-slate-200 leading-snug mb-3 md:mb-6">
                                        Kích bình, thay lốp lưu động, cẩu kéo xe sự cố mọi tuyến đường Đà Nẵng. Bảo hành dịch vụ dài hạn.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="tel:0905268544" class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[10.5px] sm:text-xs md:text-sm font-bold transition-colors">
                                            Hotline: 0905.268.544
                                        </a>
                                        <a href="#bang-gia" class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[10.5px] sm:text-xs md:text-sm font-semibold transition-colors">
                                            Xem bảng giá
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút điều hướng trái / phải nhỏ gọn sát mép không đè chữ -->
                    <button
                        id="prevSlideBtn"
                        type="button"
                        aria-label="Banner trước"
                        class="absolute left-1.5 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand text-white flex items-center justify-center transition-colors"
                    >
                        <i class="fa-solid fa-chevron-left text-[11px] md:text-sm"></i>
                    </button>
                    <button
                        id="nextSlideBtn"
                        type="button"
                        aria-label="Banner tiếp theo"
                        class="absolute right-1.5 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand text-white flex items-center justify-center transition-colors"
                    >
                        <i class="fa-solid fa-chevron-right text-[11px] md:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo 2 banner -->
                    <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" class="slider-dot w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-brand transition-all" aria-label="Slide 1"></button>
                        <button type="button" onclick="goToSlide(1)" class="slider-dot w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/60 transition-all" aria-label="Slide 2"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 2: THANH DANH MỤC TRANG CHỦ NHỎ GỌN 1 HÀNG TRÊN MÁY TÍNH ==================== -->
        <section class="py-3 bg-slate-50 border-y border-slate-200">
            <div class="flatsome-container">
                <div class="flex flex-wrap lg:flex-nowrap items-center justify-center lg:justify-between gap-1.5 sm:gap-2">
                    <button type="button" onclick="filterServices('all'); scrollToSection('dich-vu')" class="cat-pill active-cat px-2.5 py-1.5 md:px-3.5 md:py-2 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap bg-brand text-white transition-colors">
                        Tất cả dịch vụ
                    </button>
                    <button type="button" onclick="filterServices('bao-duong'); scrollToSection('dich-vu')" class="cat-pill px-2.5 py-1.5 md:px-3.5 md:py-2 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand hover:text-brand transition-colors">
                        Bảo dưỡng định kỳ
                    </button>
                    <button type="button" onclick="filterServices('dong-co'); scrollToSection('dich-vu')" class="cat-pill px-2.5 py-1.5 md:px-3.5 md:py-2 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand hover:text-brand transition-colors">
                        Động cơ – Hộp số
                    </button>
                    <button type="button" onclick="filterServices('gam-lai'); scrollToSection('dich-vu')" class="cat-pill px-2.5 py-1.5 md:px-3.5 md:py-2 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand hover:text-brand transition-colors">
                        Gầm – Lái – Phanh
                    </button>
                    <button type="button" onclick="filterServices('dien-lanh'); scrollToSection('dich-vu')" class="cat-pill px-2.5 py-1.5 md:px-3.5 md:py-2 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand hover:text-brand transition-colors">
                        Điện – Điện lạnh
                    </button>
                    <button type="button" onclick="filterServices('cuu-ho'); scrollToSection('dich-vu')" class="cat-pill px-2.5 py-1.5 md:px-3.5 md:py-2 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-brand hover:text-brand transition-colors">
                        Cứu hộ ô tô 24/7
                    </button>
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 3: 4 GIÁ TRỊ CỐT LÕI (PHONG CÁCH OTOBAOKHOA / FLATSOME ICON BOX) ==================== -->
        <section class="py-6 md:py-8 bg-white">
            <div class="flatsome-container">
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5">
                    <div class="p-3.5 md:p-5 rounded-xl border border-slate-200 bg-slate-50/70 flex items-start gap-3">
                        <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-wrench text-sm md:text-base"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-[12.5px] md:text-sm font-bold text-brand-navy leading-snug">Kỹ thuật viên kinh nghiệm</h3>
                            <p class="text-[11px] md:text-xs text-slate-600 mt-0.5 leading-relaxed">Hơn 10 năm kinh nghiệm xử lý đa dạng các dòng xe du lịch & bán tải.</p>
                        </div>
                    </div>

                    <div class="p-3.5 md:p-5 rounded-xl border border-slate-200 bg-slate-50/70 flex items-start gap-3">
                        <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-file-invoice-dollar text-sm md:text-base"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-[12.5px] md:text-sm font-bold text-brand-navy leading-snug">Báo giá minh bạch</h3>
                            <p class="text-[11px] md:text-xs text-slate-600 mt-0.5 leading-relaxed">Kiểm tra rõ lỗi, thống nhất chi phí trước khi sửa chữa, không phát sinh.</p>
                        </div>
                    </div>

                    <div class="p-3.5 md:p-5 rounded-xl border border-slate-200 bg-slate-50/70 flex items-start gap-3">
                        <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-shield-halved text-sm md:text-base"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-[12.5px] md:text-sm font-bold text-brand-navy leading-snug">Phụ tùng chính hãng</h3>
                            <p class="text-[11px] md:text-xs text-slate-600 mt-0.5 leading-relaxed">Linh kiện, dầu nhớt rõ nguồn gốc, chế độ bảo hành sau sửa chữa chu đáo.</p>
                        </div>
                    </div>

                    <div class="p-3.5 md:p-5 rounded-xl border border-slate-200 bg-slate-50/70 flex items-start gap-3">
                        <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-truck-pickup text-sm md:text-base"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-[12.5px] md:text-sm font-bold text-brand-navy leading-snug">Cứu hộ ô tô 24/7</h3>
                            <p class="text-[11px] md:text-xs text-slate-600 mt-0.5 leading-relaxed">Có mặt nhanh tại Cẩm Lệ và toàn TP Đà Nẵng khi xe gặp sự cố dọc đường.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 4: DỊCH VỤ SỬA CHỮA CHÍNH (5 NHÓM + GÓI SẢN PHẨM CHIA 2 CỘT TRÊN MOBILE) ==================== -->
        <section id="dich-vu" class="py-8 md:py-12 bg-slate-50 border-t border-slate-200">
            <div class="flatsome-container">
                <!-- Tiêu đề mục chuẩn Flatsome -->
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-3 mb-6">
                    <div>
                        <h2 class="text-xl md:text-2xl font-extrabold text-brand-navy uppercase tracking-tight">
                            Dịch Vụ Sửa Chữa & Bảo Dưỡng Ô Tô
                        </h2>
                        <div class="w-16 h-1 bg-brand rounded-full mt-2"></div>
                        <p class="text-xs md:text-sm text-slate-600 mt-2">
                            Quy trình kiểm tra kỹ thuật chuẩn mực cho mọi dòng xe tại Gara Ô Tô Hồng Trung Tín.
                        </p>
                    </div>
                    <div id="searchStatusBar" class="hidden items-center gap-2 text-xs bg-white border border-slate-200 px-3 py-1.5 rounded-lg">
                        <span id="searchStatusText" class="text-slate-700 font-medium"></span>
                        <button type="button" onclick="resetSearch()" class="text-brand font-bold hover:underline">Xóa lọc</button>
                    </div>
                </div>

                <!-- 5 Nhóm dịch vụ cốt lõi (2 cột trên điện thoại, 5 cột trên máy tính - không nhãn dán, không thiếu chữ) -->
                <div id="mainServicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 md:gap-4 mb-8">
                    <!-- Được render bằng JS từ dữ liệu chuẩn để đồng bộ tìm kiếm & lọc danh mục -->
                </div>

                <!-- Danh mục các hạng mục / gói sản phẩm sửa chữa cụ thể (chia 2 cột trên điện thoại) -->
                <div class="pt-4 border-t border-slate-200">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
                        <h3 class="text-base md:text-lg font-extrabold text-brand-navy">
                            Các Gói Dịch Vụ & Hạng Mục Thực Tế Tại Xưởng
                        </h3>
                        <span class="text-xs text-slate-500">Chọn hạng mục để xem chi tiết & đặt lịch</span>
                    </div>

                    <div id="servicePackagesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 md:gap-5">
                        <!-- Render từ JS -->
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 5: GIỚI THIỆU GARA Ô TÔ HỒNG TRUNG TÍN (ROW 2 CỘT FLATSOME) ==================== -->
        <section id="gioi-thieu" class="py-10 md:py-14 bg-white border-t border-slate-200">
            <div class="flatsome-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                    <!-- Cột ảnh thực tế xưởng -->
                    <div class="lg:col-span-5">
                        <div class="grid grid-cols-2 gap-3">
                            <img
                                src="https://drive.google.com/thumbnail?id=19FKSSFk_7mhto7FhTzZSajWCLP2X7oby&sz=w900"
                                alt="Không gian xưởng Gara Ô Tô Hồng Trung Tín"
                                onerror="handleDriveFallback(this, '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'GARA HONG TRUNG TIN')"
                                class="w-full aspect-[4/3] object-cover rounded-xl border border-slate-200 shadow-sm col-span-2"
                            >
                            <img
                                src="https://drive.google.com/thumbnail?id=1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB&sz=w800"
                                alt="Khu vực kỹ thuật sửa chữa ô tô"
                                onerror="handleDriveFallback(this, '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'SUA CHUA CHUYEN NGHIEP')"
                                class="w-full aspect-[4/3] object-cover rounded-xl border border-slate-200 shadow-sm"
                            >
                            <img
                                src="https://drive.google.com/thumbnail?id=1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r&sz=w800"
                                alt="Bảo dưỡng ô tô tại Hồng Trung Tín"
                                onerror="handleDriveFallback(this, '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', 'BAO DUONG O TO')"
                                class="w-full aspect-[4/3] object-cover rounded-xl border border-slate-200 shadow-sm"
                            >
                        </div>
                    </div>

                    <!-- Cột nội dung giới thiệu -->
                    <div class="lg:col-span-7">
                        <h2 class="text-xl md:text-2xl font-extrabold text-brand-navy uppercase tracking-tight">
                            Về Gara Ô Tô Hồng Trung Tín
                        </h2>
                        <div class="w-16 h-1 bg-brand rounded-full mt-2 mb-4"></div>

                        <p class="text-sm md:text-[15px] text-slate-700 leading-relaxed mb-3">
                            <strong>Công ty TNHH MTV Hồng Trung Tín (Gara Ô Tô Hồng Trung Tín)</strong> tọa lạc tại mặt tiền <strong>87 - 89 Phạm Hùng, phường Hòa Xuân, quận Cẩm Lệ, TP Đà Nẵng</strong>. Hoạt động từ năm 2015, chúng tôi là địa chỉ tin cậy của hàng nghìn chủ xe tại Đà Nẵng và khu vực miền Trung.
                        </p>
                        <p class="text-sm md:text-[15px] text-slate-700 leading-relaxed mb-5">
                            Xưởng được đầu tư đầy đủ cầu nâng 2 trụ chuyên dụng, máy chẩn đoán lỗi điện tử đời mới, dụng cụ cân chỉnh gầm – lái – phanh và quy trình tiếp nhận minh bạch. Mọi hạng mục sửa chữa đều được kiểm tra trực tiếp cùng khách hàng, báo giá chi tiết trước khi thực hiện và bảo hành rõ ràng.
                        </p>

                        <!-- 4 chỉ số niềm tin -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 mb-6">
                            <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-center">
                                <div class="text-xl md:text-2xl font-extrabold text-brand">10+</div>
                                <div class="text-[11px] md:text-xs font-semibold text-slate-600 mt-0.5">Năm hoạt động</div>
                            </div>
                            <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-center">
                                <div class="text-xl md:text-2xl font-extrabold text-brand">5.000+</div>
                                <div class="text-[11px] md:text-xs font-semibold text-slate-600 mt-0.5">Lượt xe chăm sóc</div>
                            </div>
                            <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-center">
                                <div class="text-xl md:text-2xl font-extrabold text-brand">100%</div>
                                <div class="text-[11px] md:text-xs font-semibold text-slate-600 mt-0.5">Báo giá minh bạch</div>
                            </div>
                            <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-center">
                                <div class="text-xl md:text-2xl font-extrabold text-brand">24/7</div>
                                <div class="text-[11px] md:text-xs font-semibold text-slate-600 mt-0.5">Cứu hộ khẩn cấp</div>
                            </div>
                        </div>

                        <div class="flex flex-wrap gap-3">
                            <a href="#bao-gia-form" class="px-5 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs md:text-sm font-bold transition-colors">
                                Gửi yêu cầu tư vấn kỹ thuật
                            </a>
                            <a href="#hinh-anh-gara" class="px-5 py-2.5 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white text-xs md:text-sm font-bold transition-colors">
                                Xem hình ảnh thực tế tại Gara
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 6: BẢNG GIÁ DỊCH VỤ THAM KHẢO ==================== -->
        <section id="bang-gia" class="py-10 md:py-14 bg-slate-50 border-t border-slate-200">
            <div class="flatsome-container">
                <div class="mb-6">
                    <h2 class="text-xl md:text-2xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Bảng Giá Dịch Vụ Tham Khảo
                    </h2>
                    <div class="w-16 h-1 bg-brand rounded-full mt-2"></div>
                    <p class="text-xs md:text-sm text-slate-600 mt-2">
                        Giá thực tế phụ thuộc vào dòng xe (4 chỗ, 7 chỗ, bán tải) và loại vật tư khách hàng lựa chọn. Liên hệ <strong>0905.268.544</strong> để nhận báo giá chính xác theo biển số/đời xe.
                    </p>
                </div>

                <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-brand-navy text-white text-xs md:text-sm">
                                    <th class="py-3.5 px-4 font-bold">Hạng mục dịch vụ</th>
                                    <th class="py-3.5 px-4 font-bold">Nội dung công việc chính</th>
                                    <th class="py-3.5 px-4 font-bold whitespace-nowrap">Mức giá tham khảo</th>
                                    <th class="py-3.5 px-4 font-bold text-center whitespace-nowrap">Đặt lịch</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-xs md:text-sm">
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 5.000 km</td>
                                    <td class="py-3.5 px-4 text-slate-600">Thay nhớt động cơ, vệ sinh lọc gió, kiểm tra gầm, lốp, phanh, nước làm mát</td>
                                    <td class="py-3.5 px-4 font-bold text-brand whitespace-nowrap">Từ 650.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectServiceForQuote('Bảo dưỡng định kỳ 5.000km')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand hover:bg-brand hover:text-white font-semibold text-xs transition-colors whitespace-nowrap">Báo giá</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 10.000 – 40.000 km</td>
                                    <td class="py-3.5 px-4 text-slate-600">Thay nhớt, lọc nhớt, lọc gió động cơ/điều hòa, vệ sinh 4 cụm phanh, kiểm tra bugi & dây curoa</td>
                                    <td class="py-3.5 px-4 font-bold text-brand whitespace-nowrap">Từ 1.350.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectServiceForQuote('Bảo dưỡng định kỳ 10.000-40.000km')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand hover:bg-brand hover:text-white font-semibold text-xs transition-colors whitespace-nowrap">Báo giá</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</td>
                                    <td class="py-3.5 px-4 text-slate-600">Xử lý chảy nhớt, máy rung yếu, hao xăng, bảo dưỡng/đại tu hộp số tự động & số sàn</td>
                                    <td class="py-3.5 px-4 font-bold text-brand whitespace-nowrap">Kiểm tra & báo giá</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectServiceForQuote('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand hover:bg-brand hover:text-white font-semibold text-xs transition-colors whitespace-nowrap">Báo giá</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Gầm – Lái – Phanh</td>
                                    <td class="py-3.5 px-4 text-slate-600">Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng má phanh/đĩa phanh, thay rô-tuyn</td>
                                    <td class="py-3.5 px-4 font-bold text-brand whitespace-nowrap">Từ 350.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectServiceForQuote('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand hover:bg-brand hover:text-white font-semibold text-xs transition-colors whitespace-nowrap">Báo giá</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                                    <td class="py-3.5 px-4 text-slate-600">Vệ sinh dàn lạnh, bơm gas điều hòa chuẩn, đọc lỗi máy chẩn đoán ECU, sửa máy phát/đề</td>
                                    <td class="py-3.5 px-4 font-bold text-brand whitespace-nowrap">Từ 450.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectServiceForQuote('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand hover:bg-brand hover:text-white font-semibold text-xs transition-colors whitespace-nowrap">Báo giá</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7</td>
                                    <td class="py-3.5 px-4 text-slate-600">Kích bình ắc quy, thay lốp dự phòng lưu động, cẩu kéo xe sự cố về gara</td>
                                    <td class="py-3.5 px-4 font-bold text-brand whitespace-nowrap">Từ 200.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectServiceForQuote('Cứu hộ ô tô 24/7')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand hover:bg-brand hover:text-white font-semibold text-xs transition-colors whitespace-nowrap">Báo giá</button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 7: HÌNH ẢNH THỰC TẾ TẠI GARA (ĐỦ 9 ẢNH GOOGLE DRIVE) ==================== -->
        <section id="hinh-anh-gara" class="py-10 md:py-14 bg-white border-t border-slate-200">
            <div class="flatsome-container">
                <div class="mb-6">
                    <h2 class="text-xl md:text-2xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Hình Ảnh Thực Tế Tại Gara Hồng Trung Tín
                    </h2>
                    <div class="w-16 h-1 bg-brand rounded-full mt-2"></div>
                    <p class="text-xs md:text-sm text-slate-600 mt-2">
                        Hoạt động bảo dưỡng, sửa chữa thực tế hàng ngày tại 87 - 89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng. Bấm vào từng ảnh để phóng to.
                    </p>
                </div>

                <!-- Lưới 2 cột trên điện thoại, 3 cột trên máy tính -->
                <div id="galleryGrid" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 md:gap-4">
                    <!-- Render 9 ảnh thực tế tại gara bằng JS -->
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 8: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="bao-gia-form" class="py-10 md:py-14 bg-brand-navy text-white">
            <div class="flatsome-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                    <div class="lg:col-span-5">
                        <h2 class="text-xl md:text-2xl font-extrabold uppercase tracking-tight text-white">
                            Gửi Yêu Cầu & Nhận Báo Giá Nhanh
                        </h2>
                        <div class="w-16 h-1 bg-brand rounded-full mt-2 mb-4"></div>
                        <p class="text-xs md:text-sm text-slate-300 leading-relaxed mb-5">
                            Để lại thông tin dòng xe và tình trạng gặp phải, kỹ thuật viên Gara Ô Tô Hồng Trung Tín sẽ liên hệ tư vấn giải pháp tối ưu và báo giá chi tiết hoàn toàn miễn phí.
                        </p>
                        <div class="space-y-3 text-xs md:text-sm">
                            <div class="flex items-center gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center text-red-400 shrink-0">
                                    <i class="fa-solid fa-phone-volume"></i>
                                </span>
                                <div>
                                    <div class="text-slate-400 text-[11px]">Hotline & Cứu hộ 24/7</div>
                                    <a href="tel:0905268544" class="font-bold text-white hover:text-red-300">0905.268.544</a>
                                </div>
                            </div>
                            <div class="flex items-center gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center text-red-400 shrink-0">
                                    <i class="fa-solid fa-location-dot"></i>
                                </span>
                                <div>
                                    <div class="text-slate-400 text-[11px]">Địa chỉ xưởng dịch vụ</div>
                                    <div class="font-semibold text-white">87 - 89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng</div>
                                </div>
                            </div>
                            <div class="flex items-center gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center text-red-400 shrink-0">
                                    <i class="fa-solid fa-clock"></i>
                                </span>
                                <div>
                                    <div class="text-slate-400 text-[11px]">Giờ làm việc</div>
                                    <div class="font-semibold text-white">07:30 – 17:30 (Thứ 2 – Chủ nhật) • Cứu hộ 24/7</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Khung Form Báo Giá -->
                    <div class="lg:col-span-7">
                        <form id="quoteRequestForm" class="bg-white text-slate-800 p-5 md:p-7 rounded-xl shadow-lg">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-bold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0905.xxx.xxx" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                                <div>
                                    <label for="qCar" class="block text-xs font-bold text-slate-700 mb-1">Dòng xe / Đời xe</label>
                                    <input id="qCar" type="text" placeholder="VD: Mazda 3 2021, Toyota Vios..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                                <div>
                                    <label for="qService" class="block text-xs font-bold text-slate-700 mb-1">Dịch vụ cần báo giá</label>
                                    <select id="qService" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand">
                                        <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ</option>
                                        <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                        <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                        <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                        <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                        <option value="Tư vấn lỗi khác">Tư vấn hạng mục khác</option>
                                    </select>
                                </div>
                            </div>
                            <div class="mb-4">
                                <label for="qNote" class="block text-xs font-bold text-slate-700 mb-1">Mô tả tình trạng xe hoặc yêu cầu</label>
                                <textarea id="qNote" rows="3" placeholder="VD: Xe đi 40.000km cần bảo dưỡng cấp, điều hòa mát yếu..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
                            </div>
                            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
                                <button type="submit" class="px-6 py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-sm font-bold transition-colors">
                                    Gửi Yêu Cầu Báo Giá
                                </button>
                                <a href="https://zalo.me/0905268544" target="_blank" rel="noopener" class="px-5 py-3 rounded-lg border border-blue-600 text-blue-600 hover:bg-blue-50 text-sm font-bold text-center transition-colors">
                                    Nhắn Zalo trực tiếp: 0905.268.544
                                </a>
                            </div>

                            <!-- Thông báo sau khi gửi form (không dùng alert) -->
                            <div id="quoteSuccessMsg" class="hidden mt-4 p-3.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs md:text-sm"></div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 9: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="py-10 md:py-14 bg-white border-t border-slate-200">
            <div class="flatsome-container">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
                    <div>
                        <h2 class="text-xl md:text-2xl font-extrabold text-brand-navy uppercase tracking-tight">
                            Tin Tức & Kinh Nghiệm Chăm Sóc Xe
                        </h2>
                        <div class="w-16 h-1 bg-brand rounded-full mt-2"></div>
                    </div>

                    <!-- Danh mục các bài viết trang chủ (chữ gọn, 1 hàng trên máy tính) -->
                    <div class="flex flex-wrap md:flex-nowrap items-center gap-1.5">
                        <button type="button" onclick="filterPosts('all', this)" class="post-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-brand text-white transition-colors">
                            Tất cả bài viết
                        </button>
                        <button type="button" onclick="filterPosts('bao-duong', this)" class="post-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">
                            Bảo dưỡng định kỳ
                        </button>
                        <button type="button" onclick="filterPosts('ky-thuat', this)" class="post-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">
                            Kinh nghiệm sửa chữa
                        </button>
                        <button type="button" onclick="filterPosts('an-toan', this)" class="post-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">
                            Cẩm nang lái xe
                        </button>
                    </div>
                </div>

                <!-- Danh sách bài viết (3 ảnh tin tức người dùng cung cấp) -->
                <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-5">
                    <!-- Render từ JS -->
                </div>
            </div>
        </section>

        <!-- ==================== SECTION 10: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGAY NGOÀI TRANG CHỦ ==================== -->
        <section id="lien-he" class="py-10 md:py-14 bg-slate-50 border-t border-slate-200">
            <div class="flatsome-container">
                <div class="mb-6">
                    <h2 class="text-xl md:text-2xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Bản Đồ Đường Đi & Fanpage Gara Hồng Trung Tín
                    </h2>
                    <div class="w-16 h-1 bg-brand rounded-full mt-2"></div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                    <!-- Cột Google Map ra ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between gap-2 bg-white">
                            <div class="flex items-center gap-2 min-w-0">
                                <i class="fa-solid fa-map-location-dot text-brand"></i>
                                <span class="text-xs md:text-sm font-bold text-brand-navy truncate">87 - 89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng</span>
                            </div>
                            <a
                                href="https://www.google.com/maps/search/?api=1&query=87-89+Phạm+Hùng,+Hòa+Xuân,+Cẩm+Lệ,+Đà+Nẵng"
                                target="_blank"
                                rel="noopener"
                                class="text-xs font-bold text-brand hover:underline shrink-0"
                            >
                                Mở Google Maps
                            </a>
                        </div>
                        <div class="w-full h-[300px] sm:h-[340px] lg:flex-1 lg:min-h-[360px]">
                            <iframe
                                title="Bản đồ Gara Ô Tô Hồng Trung Tín 87-89 Phạm Hùng Đà Nẵng"
                                src="https://maps.google.com/maps?q=87-89%20Ph%E1%BA%A1m%20H%C3%B9ng%2C%20H%C3%B2a%20Xu%C3%A2n%2C%20C%E1%BA%A9m%20L%E1%BB%87%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                    </div>

                    <!-- Cột Fanpage Facebook ngay ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col justify-between">
                        <div>
                            <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between bg-white">
                                <div class="flex items-center gap-2">
                                    <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                                    <span class="text-xs md:text-sm font-bold text-brand-navy">Fanpage Facebook Chính Thức</span>
                                </div>
                                <a href="https://www.facebook.com/search/top/?q=Gara%20%C3%B4%20t%C3%B4%20H%E1%BB%93ng%20Trung%20T%C3%ADn%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener" class="text-xs font-semibold text-[#1877F2] hover:underline">
                                    Xem trang
                                </a>
                            </div>

                            <!-- Card giao diện Fanpage trực quan (luôn hiển thị sắc nét, không bị trống khi chặn cookie) -->
                            <div class="relative h-36 sm:h-40 bg-brand-navy overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z&sz=w900"
                                    alt="Ảnh bìa Fanpage Gara Ô Tô Hồng Trung Tín"
                                    onerror="handleDriveFallback(this, '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', 'FANPAGE HONG TRUNG TIN')"
                                    class="w-full h-full object-cover opacity-80"
                                >
                                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                                <div class="absolute bottom-3 left-3.5 right-3.5 flex items-center gap-3">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL&sz=w256"
                                        alt="Avatar Fanpage Hồng Trung Tín"
                                        onerror="handleDriveFallback(this, '1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL', 'HTT')"
                                        class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white shadow shrink-0"
                                    >
                                    <div class="min-w-0 text-white">
                                        <div class="text-sm font-extrabold leading-tight truncate">Gara Ô Tô Hồng Trung Tín</div>
                                        <div class="text-[11px] text-slate-200 mt-0.5">Sửa chữa & Bảo dưỡng ô tô • Đà Nẵng</div>
                                    </div>
                                </div>
                            </div>

                            <div class="p-4 space-y-3 text-xs md:text-[13px] text-slate-700">
                                <p class="leading-relaxed">
                                    Cập nhật hàng ngày hình ảnh bảo dưỡng, đại tu động cơ, sửa điện lạnh và các ưu đãi kiểm tra xe miễn phí tại <strong>87 - 89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng</strong>.
                                </p>
                                <div class="grid grid-cols-3 gap-2">
                                    <img src="https://drive.google.com/thumbnail?id=1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY&sz=w400" onerror="handleDriveFallback(this, '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', 'GARA')" alt="Hoạt động Gara 1" class="w-full aspect-square object-cover rounded-lg border border-slate-200">
                                    <img src="https://drive.google.com/thumbnail?id=1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr&sz=w400" onerror="handleDriveFallback(this, '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', 'GARA')" alt="Hoạt động Gara 2" class="w-full aspect-square object-cover rounded-lg border border-slate-200">
                                    <img src="https://drive.google.com/thumbnail?id=1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN&sz=w400" onerror="handleDriveFallback(this, '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', 'GARA')" alt="Hoạt động Gara 3" class="w-full aspect-square object-cover rounded-lg border border-slate-200">
                                </div>
                            </div>
                        </div>

                        <div class="p-4 pt-0 flex flex-wrap gap-2">
                            <a
                                href="https://www.facebook.com/search/top/?q=Gara%20%C3%B4%20t%C3%B4%20H%E1%BB%93ng%20Trung%20T%C3%ADn"
                                target="_blank"
                                rel="noopener"
                                class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-[#1877F2] hover:bg-[#1465CC] text-white text-xs font-bold transition-colors"
                            >
                                <i class="fa-brands fa-facebook-f"></i>
                                Theo dõi Fanpage
                            </a>
                            <a
                                href="https://zalo.me/0905268544"
                                target="_blank"
                                rel="noopener"
                                class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-brand-navy text-xs font-bold transition-colors"
                            >
                                <i class="fa-solid fa-comments text-blue-600"></i>
                                Nhắn tin tư vấn
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-navy text-slate-300 pt-10 pb-20 md:pb-8 border-t-4 border-brand">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-slate-800">
                <!-- Cột 1: Thông tin gara -->
                <div>
                    <div class="flex items-center gap-2.5 mb-3">
                        <img
                            src="https://drive.google.com/thumbnail?id=1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL&sz=w300"
                            alt="Logo Gara Ô Tô Hồng Trung Tín"
                            onerror="handleDriveFallback(this, '1fLcz3OeZlDXKRAZGyBhtJtuTQFuF6IfL', 'HTT')"
                            class="h-10 w-auto bg-white rounded-md p-1 object-contain"
                        >
                        <div>
                            <div class="text-sm font-extrabold text-white">GARA HỒNG TRUNG TÍN</div>
                            <div class="text-[11px] text-slate-400">hongtrungtin.com</div>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-slate-400">
                        Công ty TNHH MTV Hồng Trung Tín (MST: 0401689965) – Trung tâm sửa chữa, bảo dưỡng ô tô và cứu hộ 24/7 uy tín tại Cẩm Lệ, TP Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Danh mục dịch vụ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Dịch vụ sửa chữa</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#dich-vu" onclick="filterServices('bao-duong')" class="hover:text-white transition-colors">Bảo dưỡng định kỳ</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('dong-co')" class="hover:text-white transition-colors">Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('gam-lai')" class="hover:text-white transition-colors">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('dien-lanh')" class="hover:text-white transition-colors">Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cuu-ho')" class="hover:text-white transition-colors">Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Liên kết nhanh -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Danh mục trang web</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#trang-chu" class="hover:text-white transition-colors">Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-white transition-colors">Giới thiệu</a></li>
                        <li><a href="#bang-gia" class="hover:text-white transition-colors">Bảng giá dịch vụ</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition-colors">Tin tức & Cẩm nang xe</a></li>
                        <li><a href="#lien-he" class="hover:text-white transition-colors">Liên hệ & Chỉ đường</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Thông tin liên hệ</h4>
                    <ul class="space-y-2.5 text-xs">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-brand mt-0.5"></i>
                            <span>87 - 89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-brand"></i>
                            <a href="tel:0905268544" class="font-bold text-white hover:text-red-300">0905.268.544</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-brand"></i>
                            <span>hongtrungtin.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-clock text-brand"></i>
                            <span>07:30 – 17:30 (T2 - CN) • Cứu hộ 24/7</span>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-slate-400">
                <div>© 2026 Gara Ô Tô Hồng Trung Tín – hongtrungtin.com. Bảo lưu mọi quyền.</div>
                <div>Địa chỉ: 87 - 89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng</div>
            </div>
        </div>
    </footer>

    <!-- ==================== CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MÁY TÍNH & ĐIỆN THOẠI) ==================== -->
    <!-- Hiển thị trên Máy tính & Tablet: Cụm nút nổi gọn gàng góc phải dưới -->
    <div class="hidden md:flex fixed right-4 bottom-6 z-50 flex-col gap-2.5">
        <a
            href="https://zalo.me/0905268544"
            target="_blank"
            rel="noopener"
            aria-label="Chat Zalo Gara Hồng Trung Tín"
            class="group flex items-center gap-2 px-3.5 py-2.5 rounded-full bg-[#0068FF] hover:bg-[#0055D4] text-white shadow-lg transition-all"
        >
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center">Zalo</span>
            <span class="text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <a
            href="https://www.facebook.com/search/top/?q=Gara%20%C3%B4%20t%C3%B4%20H%E1%BB%93ng%20Trung%20T%C3%ADn"
            target="_blank"
            rel="noopener"
            aria-label="Facebook Gara Hồng Trung Tín"
            class="group flex items-center gap-2 px-3.5 py-2.5 rounded-full bg-[#1877F2] hover:bg-[#1465CC] text-white shadow-lg transition-all"
        >
            <span class="w-6 h-6 rounded-full bg-white text-[#1877F2] flex items-center justify-center">
                <i class="fa-brands fa-facebook-f text-xs"></i>
            </span>
            <span class="text-xs font-bold pr-1">Facebook</span>
        </a>

        <a
            href="tel:0905268544"
            aria-label="Gọi Hotline 0905.268.544"
            class="hotline-pulse flex items-center gap-2 px-3.5 py-2.5 rounded-full bg-brand hover:bg-brand-dark text-white shadow-lg transition-all"
        >
            <span class="w-6 h-6 rounded-full bg-white text-brand flex items-center justify-center">
                <i class="fa-solid fa-phone text-xs"></i>
            </span>
            <span class="text-xs font-bold pr-1">0905.268.544</span>
        </a>
    </div>

    <!-- Hiển thị trên Điện thoại: Thanh liên hệ nổi cố định dưới cùng màn hình, 3 nút đều nhau, không tràn viền -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] px-2 py-2">
        <div class="grid grid-cols-3 gap-2 w-full">
            <a href="https://zalo.me/0905268544" target="_blank" rel="noopener" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-bold">
                <span class="px-1 py-0.5 rounded bg-white text-[#0068FF] text-[10px] font-extrabold leading-none">Z</span>
                <span>Zalo</span>
            </a>
            <a href="https://www.facebook.com/search/top/?q=Gara%20%C3%B4%20t%C3%B4%20H%E1%BB%93ng%20Trung%20T%C3%ADn" target="_blank" rel="noopener" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold">
                <i class="fa-brands fa-facebook-f text-xs"></i>
                <span>Facebook</span>
            </a>
            <a href="tel:0905268544" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-brand text-white text-xs font-bold">
                <i class="fa-solid fa-phone text-xs"></i>
                <span>Hotline</span>
            </a>
        </div>
    </div>

    <!-- ==================== MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / PHÓNG TO ẢNH ==================== -->
    <div id="detailModal" class="hidden fixed inset-0 z-50 bg-black/70 p-3 sm:p-6 flex items-center justify-center">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl relative">
            <button
                type="button"
                onclick="closeDetailModal()"
                aria-label="Đóng cửa sổ"
                class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-slate-900/75 hover:bg-brand text-white flex items-center justify-center"
            >
                <i class="fa-solid fa-xmark text-sm"></i>
            </button>
            <div id="detailModalContent" class="p-4 sm:p-6 clear-both"></div>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm tự động dự phòng ảnh Google Drive:
         * 1. Thử link lh3.googleusercontent.com nếu thumbnail lỗi
         * 2. Cuối cùng dùng placeholder rõ chữ để không bao giờ vỡ ảnh
         */
        function handleDriveFallback(imgEl, fileId, labelText) {
            const step = imgEl.getAttribute('data-fb-step') || '0';
            if (step === '0') {
                imgEl.setAttribute('data-fb-step', '1');
                imgEl.src = 'https://lh3.googleusercontent.com/d/' + fileId + '=w1200';
            } else {
                imgEl.onerror = null;
                const safeText = encodeURIComponent(labelText || 'Gara Hong Trung Tin');
                imgEl.src = 'https://placehold.co/800x600/131F33/FFFFFF?text=' + safeText;
            }
        }

        function driveImgUrl(id, size = 'w900') {
            return 'https://drive.google.com/thumbnail?id=' + id + '&sz=' + size;
        }

        /* ==================== DỮ LIỆU 5 NHÓM DỊCH VỤ CHÍNH ==================== */
        const MAIN_SERVICES = [
            {
                id: 'bao-duong',
                category: 'bao-duong',
                title: 'Bảo dưỡng định kỳ',
                desc: 'Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).',
                driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
                details: [
                    'Thay dầu nhớt động cơ chính hãng phù hợp từng dòng xe (xăng/dầu).',
                    'Thay lọc nhớt, lọc gió động cơ, lọc gió điều hòa theo mốc km chuẩn hãng.',
                    'Kiểm tra tổng thể hệ thống phanh, nước làm mát, dây curoa, lốp và bình ắc quy.',
                    'Reset đèn nhắc bảo dưỡng và lưu lịch sử chăm sóc xe định kỳ.'
                ]
            },
            {
                id: 'dong-co',
                category: 'dong-co',
                title: 'Sửa chữa Động cơ – Hộp số',
                desc: 'Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.',
                driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
                details: [
                    'Kiểm tra và xử lý triệt để tình trạng rò rỉ nhớt máy, nóng máy, rung giật, hao nhiên liệu.',
                    'Hạ máy đại tu động cơ, thay xéc-măng, bạc biên, phớt ghít, ron quy lát chuẩn kỹ thuật.',
                    'Sửa chữa, bảo dưỡng thay dầu tuần hoàn hộp số tự động (AT/CVT) và hộp số sàn.',
                    'Vệ sinh kim phun, họng ga, buồng đốt giúp động cơ bốc và tiết kiệm xăng.'
                ]
            },
            {
                id: 'gam-lai',
                category: 'gam-lai',
                title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
                desc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.',
                driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
                details: [
                    'Kiểm tra xử lý tiếng kêu lọc cọc dưới gầm, thay cao su càng A, rô-tuyn lái, rô-tuyn cân bằng.',
                    'Thay phuộc giảm xóc, bát bèo, phục hồi thước lái trợ lực dầu & thước lái điện.',
                    'Bảo dưỡng vệ sinh 4 cụm phanh, láng đĩa phanh, thay má phanh chính hãng và dầu phanh.',
                    'Cân chỉnh độ chụm thước lái giúp xe đi thẳng êm ái, chống mòn lốp lệch.'
                ]
            },
            {
                id: 'dien-lanh',
                category: 'dien-lanh',
                title: 'Điện – Điện lạnh ô tô',
                desc: 'Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa hệ thống khởi động/máy phát.',
                driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
                details: [
                    'Đọc mã lỗi, xóa lỗi và phân tích dữ liệu hộp đen ECU bằng máy chẩn đoán chuyên dụng.',
                    'Vệ sinh dàn lạnh nội soi/tháo lắp, thay phin lọc gas, nạp gas lạnh R134a chuẩn áp suất.',
                    'Sửa chữa lốc lạnh, van tiết lưu, quạt két nước, xử lý điều hòa không mát hoặc có mùi hôi.',
                    'Sửa chữa củ đề khởi động, máy phát điện, kiểm tra rò điện và thay thế bình ắc quy.'
                ]
            },
            {
                id: 'cuu-ho',
                category: 'cuu-ho',
                title: 'Cứu hộ ô tô 24/7',
                desc: 'Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố.',
                driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
                details: [
                    'Kích bình ắc quy lưu động, hỗ trợ thay bình ắc quy mới tận nơi nhanh chóng.',
                    'Hỗ trợ thay lốp dự phòng, vá lốp khẩn cấp khi xe cán đinh giữa đường.',
                    'Xe cứu hộ chuyên dụng cẩu kéo an toàn ô tô chết máy, ngập nước hoặc va chạm về gara.',
                    'Trực hotline 24/7 tại Cẩm Lệ và tất cả các quận huyện TP Đà Nẵng.'
                ]
            }
        ];

        /* ==================== DỮ LIỆU GÓI DỊCH VỤ / SẢN PHẨM THỰC TẾ (CHIA 2 CỘT TRÊN MOBILE) ==================== */
        const SERVICE_PACKAGES = [
            {
                title: 'Gói Bảo Dưỡng Cấp 5.000km – 10.000km',
                category: 'bao-duong',
                price: 'Từ 650.000đ',
                driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
                summary: 'Thay nhớt máy, lọc nhớt, vệ sinh lọc gió và kiểm tra an toàn tổng quát gầm, phanh, lốp.'
            },
            {
                title: 'Gói Bảo Dưỡng Lớn Cấp 40.000km',
                category: 'bao-duong',
                price: 'Từ 2.450.000đ',
                driveId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r',
                summary: 'Thay nhớt, lọc nhớt, lọc gió động cơ, lọc gió điều hòa, dầu phanh, nước làm mát, vệ sinh 4 phanh.'
            },
            {
                title: 'Đại Tu Động Cơ & Xử Lý Chảy Nhớt Máy',
                category: 'dong-co',
                price: 'Báo giá trực tiếp',
                driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
                summary: 'Khắc phục triệt để máy rung yếu, hao xăng, thổi ron, rò rỉ dầu nhớt khoang máy.'
            },
            {
                title: 'Bảo Dưỡng & Sửa Chữa Hộp Số Tự Động / Số Sàn',
                category: 'dong-co',
                price: 'Từ 1.200.000đ',
                driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB',
                summary: 'Thay dầu hộp số đúng chuẩn, xử lý lỗi sang số giật, trễ số, trượt côn.'
            },
            {
                title: 'Cân Chỉnh Thước Lái & Thay Rô-Tuyn Gầm',
                category: 'gam-lai',
                price: 'Từ 450.000đ',
                driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
                summary: 'Xử lý vô lăng lệch, xe nhao lái, kêu lục cục qua gờ giảm tốc, thay phuộc giảm xóc.'
            },
            {
                title: 'Bảo Dưỡng Hệ Thống Phanh & Thay Má Phanh',
                category: 'gam-lai',
                price: 'Từ 350.000đ',
                driveId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY',
                summary: 'Vệ sinh 4 cụm phanh, tra mỡ ắc phanh, láng đĩa phanh, thay má phanh chính hãng.'
            },
            {
                title: 'Vệ Sinh Dàn Lạnh & Bơm Gas Điều Hòa Ô Tô',
                category: 'dien-lanh',
                price: 'Từ 450.000đ',
                driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
                summary: 'Khử mùi hôi điều hòa, làm lạnh sâu nhanh chóng, kiểm tra lốc lạnh và rò rỉ gas.'
            },
            {
                title: 'Cứu Hộ Kích Bình, Thay Lốp & Cẩu Kéo 24/7',
                category: 'cuu-ho',
                price: 'Từ 200.000đ',
                driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
                summary: 'Hỗ trợ nhanh chỉ sau 15 – 20 phút tại Cẩm Lệ và toàn khu vực TP Đà Nẵng.'
            }
        ];

        /* ==================== DỮ LIỆU 9 ẢNH THỰC TẾ TẠI GARA ==================== */
        const GALLERY_PHOTOS = [
            { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực tiếp nhận và sửa chữa xe tại Gara Hồng Trung Tín' },
            { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Kiểm tra kỹ thuật và bảo dưỡng xe cho khách hàng Đà Nẵng' },
            { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Hệ thống cầu nâng chuyên dụng phục vụ sửa chữa gầm máy' },
            { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Kỹ thuật viên kiểm tra khoang động cơ tỉ mỉ từng chi tiết' },
            { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Thực hiện bảo dưỡng định kỳ đúng quy trình chuẩn xưởng' },
            { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Kiểm tra hệ thống phanh, gầm và lốp đảm bảo vận hành an toàn' },
            { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Chẩn đoán lỗi hệ thống điện – điện lạnh bằng thiết bị chuyên dụng' },
            { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Không gian xưởng rộng rãi tại 87 - 89 Phạm Hùng, Cẩm Lệ' },
            { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Bàn giao xe sạch sẽ, kiểm tra kỹ lưỡng trước khi xuất xưởng' }
        ];

        /* ==================== DỮ LIỆU 3 BÀI VIẾT TIN TỨC (3 ẢNH NGƯỜI DÙNG CUNG CẤP) ==================== */
        const NEWS_POSTS = [
            {
                id: 'post-1',
                category: 'bao-duong',
                categoryLabel: 'Bảo dưỡng định kỳ',
                date: '05/12/2026',
                title: 'Lịch bảo dưỡng ô tô định kỳ theo mốc 5.000km – 40.000km chủ xe cần nhớ',
                driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                excerpt: 'Tuân thủ các mốc bảo dưỡng định kỳ giúp động cơ bền bỉ, tiết kiệm nhiên liệu và tránh các hư hỏng nặng tốn kém chi phí sửa chữa.',
                content: 'Bảo dưỡng ô tô định kỳ là cách tốt nhất để kéo dài tuổi thọ xe và đảm bảo an toàn trên mọi hành trình. Ở mốc 5.000km, chủ xe cần thay nhớt động cơ, vệ sinh lọc gió và kiểm tra áp suất lốp. Mốc 10.000km nên thay lọc nhớt, đảo lốp và kiểm tra hệ thống phanh. Đến mốc bảo dưỡng lớn 40.000km, cần thay lọc gió động cơ, lọc gió điều hòa, dầu phanh, kiểm tra bugi, nước làm mát và hệ thống treo gầm tại Gara Ô Tô Hồng Trung Tín.'
            },
            {
                id: 'post-2',
                category: 'ky-thuat',
                categoryLabel: 'Kinh nghiệm sửa chữa',
                date: '02/12/2026',
                title: 'Dấu hiệu nhận biết hệ thống phanh và gầm lái ô tô cần kiểm tra ngay',
                driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                excerpt: 'Phanh có tiếng kêu rít, đạp phanh sâu hoặc vô lăng rung lắc khi chạy tốc độ cao là cảnh báo quan trọng cần mang xe vào gara kiểm tra sớm.',
                content: 'Hệ thống phanh và gầm lái quyết định trực tiếp đến sự an toàn khi lưu thông. Nếu bạn nhận thấy má phanh phát ra tiếng kêu ken két, xe bị nhao lái sang một bên, gầm có tiếng lục cục khi qua ổ gà hoặc giảm xóc chảy dầu, hãy đưa xe đến Gara Hồng Trung Tín (87-89 Phạm Hùng, Cẩm Lệ) để được kỹ thuật viên nâng cầu kiểm tra miễn phí và xử lý kịp thời.'
            },
            {
                id: 'post-3',
                category: 'an-toan',
                categoryLabel: 'Cẩm nang lái xe',
                date: '28/11/2026',
                title: 'Cách sử dụng và bảo dưỡng điều hòa ô tô mát sâu, không mùi khó chịu',
                driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                excerpt: 'Vệ sinh dàn lạnh, thay lọc gió điều hòa định kỳ và kiểm tra gas lạnh giúp cabin luôn thoáng mát, bảo vệ sức khỏe gia đình.',
                content: 'Trong điều kiện khí hậu nắng nóng tại Đà Nẵng, hệ thống điều hòa ô tô hoạt động với cường độ rất cao. Chủ xe nên thay lọc gió điều hòa sau mỗi 15.000 – 20.000km, vệ sinh dàn lạnh định kỳ 1 năm/lần để loại bỏ nấm mốc và vi khuẩn gây mùi. Đồng thời nên tắt A/C trước khi tắt máy 1 – 2 phút để quạt gió làm khô dàn lạnh.'
            }
        ];

        /* ==================== RENDER GIAO DIỆN ==================== */
        let currentCategory = 'all';
        let currentSearchKeyword = '';

        function renderMainServices() {
            const container = document.getElementById('mainServicesGrid');
            const filtered = MAIN_SERVICES.filter(item => {
                const matchCat = currentCategory === 'all' || item.category === currentCategory;
                const q = currentSearchKeyword.trim().toLowerCase();
                const matchSearch = !q || item.title.toLowerCase().includes(q) || item.desc.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                container.innerHTML = '<div class="col-span-full text-center py-6 bg-white rounded-xl border border-slate-200 text-xs sm:text-sm text-slate-600">Không tìm thấy nhóm dịch vụ phù hợp. Hãy thử từ khóa khác hoặc bấm Xóa lọc.</div>';
                return;
            }

            container.innerHTML = filtered.map(item => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand/40 transition-all flex flex-col">
                    <div class="w-full aspect-[4/3] overflow-hidden bg-slate-100">
                        <img
                            src="${driveImgUrl(item.driveId, 'w800')}"
                            alt="${item.title}"
                            onerror="handleDriveFallback(this, '${item.driveId}', '${item.title}')"
                            class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-3 md:p-4 flex flex-col flex-1 justify-between">
                        <div>
                            <h3 class="text-[13px] sm:text-sm font-bold text-brand-navy leading-snug break-words mb-1.5">
                                ${item.title}
                            </h3>
                            <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed break-words">
                                ${item.desc}
                            </p>
                        </div>
                        <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button
                                type="button"
                                onclick="openServiceDetail('${item.id}')"
                                class="text-[11.5px] sm:text-xs font-bold text-brand hover:underline"
                            >
                                Xem chi tiết →
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function renderServicePackages() {
            const container = document.getElementById('servicePackagesGrid');
            const filtered = SERVICE_PACKAGES.filter(item => {
                const matchCat = currentCategory === 'all' || item.category === currentCategory;
                const q = currentSearchKeyword.trim().toLowerCase();
                const matchSearch = !q || item.title.toLowerCase().includes(q) || item.summary.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                container.innerHTML = '<div class="col-span-full text-center py-6 bg-white rounded-xl border border-slate-200 text-xs sm:text-sm text-slate-600">Chưa có gói dịch vụ khớp với từ khóa tìm kiếm.</div>';
                return;
            }

            container.innerHTML = filtered.map((pkg, idx) => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                    <div class="w-full aspect-[4/3] overflow-hidden bg-slate-100">
                        <img
                            src="${driveImgUrl(pkg.driveId, 'w800')}"
                            alt="${pkg.title}"
                            onerror="handleDriveFallback(this, '${pkg.driveId}', 'GARA HONG TRUNG TIN')"
                            class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-3 md:p-4 flex flex-col flex-1 justify-between">
                        <div>
                            <h4 class="text-[12.5px] sm:text-sm font-bold text-brand-navy leading-snug break-words mb-1.5">
                                ${pkg.title}
                            </h4>
                            <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed break-words mb-2.5">
                                ${pkg.summary}
                            </p>
                        </div>
                        <div class="pt-2.5 border-t border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                            <span class="text-[12.5px] sm:text-sm font-extrabold text-brand">${pkg.price}</span>
                            <button
                                type="button"
                                onclick="selectServiceForQuote('${pkg.title.replace(/'/g, "\\'")}')"
                                class="w-full sm:w-auto px-2.5 py-1.5 rounded-lg bg-brand-navy hover:bg-brand text-white text-[11px] font-semibold transition-colors text-center"
                            >
                                Nhận báo giá
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function renderGallery() {
            const container = document.getElementById('galleryGrid');
            container.innerHTML = GALLERY_PHOTOS.map((photo, index) => `
                <figure
                    onclick="openPhotoLightbox(${index})"
                    class="group cursor-pointer rounded-xl overflow-hidden border border-slate-200 bg-slate-100 shadow-sm"
                >
                    <div class="w-full aspect-[4/3] overflow-hidden">
                        <img
                            src="${driveImgUrl(photo.id, 'w900')}"
                            alt="${photo.caption}"
                            onerror="handleDriveFallback(this, '${photo.id}', 'HINH ANH GARA')"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                </figure>
            `).join('');
        }

        function renderNews(cat = 'all') {
            const container = document.getElementById('newsGrid');
            const list = cat === 'all' ? NEWS_POSTS : NEWS_POSTS.filter(p => p.category === cat);

            container.innerHTML = list.map(post => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                    <div class="w-full aspect-[16/10] overflow-hidden bg-slate-100 cursor-pointer" onclick="openPostDetail('${post.id}')">
                        <img
                            src="${driveImgUrl(post.driveId, 'w900')}"
                            alt="${post.title}"
                            onerror="handleDriveFallback(this, '${post.driveId}', 'TIN TUC O TO')"
                            class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-4 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="flex items-center justify-between text-[11px] text-slate-500 mb-2">
                                <span class="font-semibold text-brand">${post.categoryLabel}</span>
                                <span>${post.date}</span>
                            </div>
                            <h3
                                onclick="openPostDetail('${post.id}')"
                                class="text-sm md:text-[15px] font-bold text-brand-navy hover:text-brand leading-snug mb-2 cursor-pointer break-words"
                            >
                                ${post.title}
                            </h3>
                            <p class="text-xs text-slate-600 leading-relaxed mb-3">
                                ${post.excerpt}
                            </p>
                        </div>
                        <button
                            type="button"
                            onclick="openPostDetail('${post.id}')"
                            class="text-xs font-bold text-brand hover:underline text-left"
                        >
                            Đọc chi tiết bài viết →
                        </button>
                    </div>
                </article>
            `).join('');
        }

        /* ==================== LỌC DANH MỤC & TÌM KIẾM ==================== */
        function filterServices(cat) {
            currentCategory = cat;
            document.querySelectorAll('.cat-pill').forEach(btn => {
                btn.classList.remove('bg-brand', 'text-white');
                btn.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
            });

            const mapOrder = ['all', 'bao-duong', 'dong-co', 'gam-lai', 'dien-lanh', 'cuu-ho'];
            const idx = mapOrder.indexOf(cat);
            const pills = document.querySelectorAll('.cat-pill');
            if (idx >= 0 && pills[idx]) {
                pills[idx].classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
                pills[idx].classList.add('bg-brand', 'text-white');
            }

            updateSearchStatusBar();
            renderMainServices();
            renderServicePackages();
        }

        function filterPosts(cat, clickedBtn) {
            document.querySelectorAll('.post-cat-btn').forEach(btn => {
                btn.classList.remove('bg-brand', 'text-white');
                btn.classList.add('bg-slate-100', 'text-slate-700');
            });
            if (clickedBtn) {
                clickedBtn.classList.remove('bg-slate-100', 'text-slate-700');
                clickedBtn.classList.add('bg-brand', 'text-white');
            }
            renderNews(cat);
        }

        function executeSearch(keyword) {
            currentSearchKeyword = keyword || '';
            currentCategory = 'all';
            updateSearchStatusBar();
            renderMainServices();
            renderServicePackages();
            scrollToSection('dich-vu');
        }

        function resetSearch() {
            currentSearchKeyword = '';
            document.getElementById('searchInputDesktop').value = '';
            document.getElementById('searchInputMobile').value = '';
            filterServices('all');
        }

        function updateSearchStatusBar() {
            const bar = document.getElementById('searchStatusBar');
            const text = document.getElementById('searchStatusText');
            if (currentSearchKeyword.trim() !== '' || currentCategory !== 'all') {
                bar.classList.remove('hidden');
                bar.classList.add('flex');
                if (currentSearchKeyword.trim() !== '') {
                    text.textContent = 'Kết quả tìm kiếm: "' + currentSearchKeyword + '"';
                } else {
                    const found = MAIN_SERVICES.find(s => s.category === currentCategory);
                    text.textContent = 'Đang xem: ' + (found ? found.title : 'Tất cả');
                }
            } else {
                bar.classList.add('hidden');
                bar.classList.remove('flex');
            }
        }

        function scrollToSection(id) {
            const el = document.getElementById(id);
            if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function selectServiceForQuote(serviceName) {
            const selectEl = document.getElementById('qService');
            const noteEl = document.getElementById('qNote');
            let matched = false;
            for (let i = 0; i < selectEl.options.length; i++) {
                if (serviceName.toLowerCase().includes(selectEl.options[i].value.toLowerCase().slice(0, 8))) {
                    selectEl.selectedIndex = i;
                    matched = true;
                    break;
                }
            }
            if (!matched) selectEl.value = 'Tư vấn lỗi khác';
            noteEl.value = 'Cần tư vấn và báo giá dịch vụ: ' + serviceName;
            scrollToSection('bao-gia-form');
            setTimeout(() => document.getElementById('qName').focus(), 450);
        }

        /* ==================== MODAL XEM CHI TIẾT & LIGHTBOX ẢNH ==================== */
        function openServiceDetail(serviceId) {
            const item = MAIN_SERVICES.find(s => s.id === serviceId);
            if (!item) return;
            const modalContent = document.getElementById('detailModalContent');
            modalContent.innerHTML = `
                <img src="${driveImgUrl(item.driveId, 'w1200')}" alt="${item.title}" onerror="handleDriveFallback(this, '${item.driveId}', '${item.title}')" class="w-full aspect-[16/10] object-cover rounded-lg mb-4 border border-slate-200">
                <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy mb-2">${item.title}</h3>
                <p class="text-xs sm:text-sm text-slate-600 mb-4 leading-relaxed">${item.desc}</p>
                <div class="bg-slate-50 rounded-lg p-4 border border-slate-200 mb-5">
                    <div class="text-xs font-bold uppercase text-brand mb-2">Hạng mục thực hiện tại Gara Hồng Trung Tín</div>
                    <ul class="space-y-2 text-xs sm:text-sm text-slate-700">
                        ${item.details.map(d => '<li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand mt-1 text-xs"></i><span>' + d + '</span></li>').join('')}
                    </ul>
                </div>
                <div class="flex flex-wrap gap-2.5">
                    <button type="button" onclick="closeDetailModal(); selectServiceForQuote('${item.title}')" class="px-5 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold">
                        Nhận báo giá dịch vụ này
                    </button>
                    <a href="tel:0905268544" class="px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-slate-800 text-white text-xs sm:text-sm font-bold">
                        Gọi trực tiếp: 0905.268.544
                    </a>
                </div>
            `;
            document.getElementById('detailModal').classList.remove('hidden');
        }

        function openPostDetail(postId) {
            const post = NEWS_POSTS.find(p => p.id === postId);
            if (!post) return;
            const modalContent = document.getElementById('detailModalContent');
            modalContent.innerHTML = `
                <div class="text-xs font-semibold text-brand mb-1">${post.categoryLabel} • ${post.date}</div>
                <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy mb-3 leading-snug">${post.title}</h3>
                <img src="${driveImgUrl(post.driveId, 'w1200')}" alt="${post.title}" onerror="handleDriveFallback(this, '${post.driveId}', 'TIN TUC')" class="w-full aspect-[16/10] object-cover rounded-lg mb-4 border border-slate-200">
                <p class="text-sm text-slate-700 leading-relaxed mb-5">${post.content}</p>
                <div class="p-4 rounded-lg bg-brand-light border border-red-200 text-xs sm:text-sm text-slate-800">
                    <strong>Gara Ô Tô Hồng Trung Tín</strong> – 87 - 89 Phạm Hùng, Cẩm Lệ, TP Đà Nẵng. Hotline/Zalo tư vấn miễn phí: <a href="tel:0905268544" class="font-bold text-brand underline">0905.268.544</a>.
                </div>
            `;
            document.getElementById('detailModal').classList.remove('hidden');
        }

        function openPhotoLightbox(idx) {
            const photo = GALLERY_PHOTOS[idx];
            if (!photo) return;
            const modalContent = document.getElementById('detailModalContent');
            modalContent.innerHTML = `
                <img src="${driveImgUrl(photo.id, 'w1600')}" alt="${photo.caption}" onerror="handleDriveFallback(this, '${photo.id}', 'HINH ANH GARA')" class="w-full max-h-[68vh] object-contain rounded-lg bg-slate-900 mb-3">
                <p class="text-xs sm:text-sm font-semibold text-brand-navy text-center">${photo.caption}</p>
            `;
            document.getElementById('detailModal').classList.remove('hidden');
        }

        function closeDetailModal() {
            document.getElementById('detailModal').classList.add('hidden');
        }

        /* ==================== SLIDER 2 BANNER TỰ TRƯỢT + HỖ TRỢ VUỐT CẢM ỨNG ==================== */
        let currentSlide = 0;
        const totalSlides = 2;
        let autoSlideTimer = null;

        function updateSlider() {
            const track = document.getElementById('heroSlidesTrack');
            track.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';

            document.querySelectorAll('.slider-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('w-2', 'md:w-2.5', 'bg-white/60');
                    dot.classList.add('w-5', 'md:w-7', 'bg-brand');
                } else {
                    dot.classList.remove('w-5', 'md:w-7', 'bg-brand');
                    dot.classList.add('w-2', 'md:w-2.5', 'bg-white/60');
                }
            });
        }

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            updateSlider();
            restartAutoSlide();
        }

        function restartAutoSlide() {
            if (autoSlideTimer) clearInterval(autoSlideTimer);
            autoSlideTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSlider();
            }, 5200);
        }

        /* ==================== MENU MOBILE ==================== */
        function closeMobileMenu() {
            document.getElementById('mobileMenuDrawer').classList.add('hidden');
        }

        function toggleMobileSubmenu() {
            const sub = document.getElementById('mobileSubmenu');
            const icon = document.getElementById('mobileSubmenuIcon');
            sub.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
        }

        /* ==================== KHỞI TẠO SỰ KIỆN KHI TẢI TRANG ==================== */
        document.addEventListener('DOMContentLoaded', () => {
            renderMainServices();
            renderServicePackages();
            renderGallery();
            renderNews('all');

            // Khởi chạy slider tự trượt
            updateSlider();
            restartAutoSlide();

            document.getElementById('prevSlideBtn').addEventListener('click', () => goToSlide(currentSlide - 1));
            document.getElementById('nextSlideBtn').addEventListener('click', () => goToSlide(currentSlide + 1));

            // Hỗ trợ vuốt cảm ứng trên điện thoại cho 2 banner
            const sliderEl = document.getElementById('heroSlider');
            let touchStartX = 0;
            sliderEl.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', (e) => {
                const diff = touchStartX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                }
            }, { passive: true });

            // Nút mở menu & tìm kiếm trên điện thoại
            document.getElementById('mobileMenuToggle').addEventListener('click', () => {
                document.getElementById('mobileMenuDrawer').classList.toggle('hidden');
                document.getElementById('mobileSearchBox').classList.add('hidden');
            });
            document.getElementById('mobileSearchToggle').addEventListener('click', () => {
                document.getElementById('mobileSearchBox').classList.toggle('hidden');
                document.getElementById('mobileMenuDrawer').classList.add('hidden');
            });

            // Xử lý form tìm kiếm
            document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
                e.preventDefault();
                executeSearch(document.getElementById('searchInputDesktop').value);
            });
            document.getElementById('mobileSearchForm').addEventListener('submit', (e) => {
                e.preventDefault();
                executeSearch(document.getElementById('searchInputMobile').value);
                document.getElementById('mobileSearchBox').classList.add('hidden');
            });

            // Xử lý Form yêu cầu báo giá trên trang chủ
            document.getElementById('quoteRequestForm').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                const service = document.getElementById('qService').value;
                const msgBox = document.getElementById('quoteSuccessMsg');

                msgBox.innerHTML = '<strong>Đã tiếp nhận yêu cầu!</strong> Cảm ơn anh/chị <strong>' + name + '</strong>. Kỹ thuật viên Gara Hồng Trung Tín sẽ gọi lại số <strong>' + phone + '</strong> để tư vấn & báo giá dịch vụ <strong>' + service + '</strong> trong ít phút tới.';
                msgBox.classList.remove('hidden');
                e.target.reset();
            });

            // Đóng modal khi bấm ra vùng tối bên ngoài
            document.getElementById('detailModal').addEventListener('click', (e) => {
                if (e.target.id === 'detailModal') closeDetailModal();
            });
        });
    </script>
</body>
</html>
