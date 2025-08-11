# xzmuuuu.github.io
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>升学宴邀请函</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
  <script>
    // Tailwind 配置
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: '#C41E3A',    // 喜庆红
            secondary: '#D4AF37',  // 金色
            accent: '#FFF8E7',     // 米白色
            dark: '#2D2A32'        // 深色文字
          },
          fontFamily: {
            serif: ['"Noto Serif SC"', 'serif'],
            sans: ['"Noto Sans SC"', 'sans-serif']
          },
        },
      }
    }
  </script>
  <style type="text/tailwindcss">
    @layer utilities {
      .text-shadow {
        text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
      }
      .text-shadow-lg {
        text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.3);
      }
      .bg-pattern {
        background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23d4af37' fill-opacity='0.1'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
      }
      .animate-float {
        animation: float 6s ease-in-out infinite;
      }
      @keyframes float {
        0% { transform: translateY(0px); }
        50% { transform: translateY(-20px); }
        100% { transform: translateY(0px); }
      }
      .animate-pulse-slow {
        animation: pulse 4s cubic-bezier(0.4, 0, 0.6, 1) infinite;
      }
    }
  </style>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;700&family=Noto+Serif+SC:wght@600;700;900&display=swap" rel="stylesheet">
</head>
<body class="bg-accent bg-pattern min-h-screen font-sans text-dark overflow-x-hidden">
  <!-- 页面加载动画 -->
  <div id="loader" class="fixed inset-0 z-50 flex items-center justify-center bg-accent">
    <div class="text-center">
      <div class="w-20 h-20 border-4 border-primary border-t-transparent rounded-full animate-spin mx-auto mb-4"></div>
      <p class="text-primary font-serif text-xl">loading...</p>
    </div>
  </div>

  <!-- 邀请函头部 -->
  <header class="relative pt-12 pb-8 md:pt-20 md:pb-16 overflow-hidden">
    <div class="absolute inset-0 bg-primary/5 -z-10"></div>
    <div class="container mx-auto px-4 text-center">
      <div class="relative inline-block">
        <h1 class="font-serif font-black text-[clamp(2.5rem,8vw,4.5rem)] text-primary text-shadow-lg leading-tight">
          升学喜宴
        </h1>
        </div>
      </div>
      <p class="mt-4 md:mt-6 text-[clamp(1rem,3vw,1.25rem)] text-dark/80 max-w-2xl mx-auto">
        诚挚邀请您参加我们的升学庆典，共享喜悦时刻
      </p>
    </div>
  </header>

  <!-- 邀请函主体 -->
  <main class="container mx-auto px-4 pb-20">
    <!-- 主角信息 -->
    <section class="max-w-3xl mx-auto bg-white/80 backdrop-blur-sm rounded-2xl shadow-xl p-6 md:p-10 mb-12 transform transition-all duration-500 hover:shadow-2xl">
      <div class="flex flex-col md:flex-row items-center gap-8">
        <div class="w-36 h-36 md:w-48 md:h-48 rounded-full overflow-hidden border-4 border-primary/30 shadow-lg">
          <img src="D:\邀请函资源\Photo.jpg" alt="学子照片" class="w-full h-full object-cover transition-transform duration-700 hover:scale-110">
        </div>
        <div class="text-center md:text-left">
          <h2 class="font-serif font-bold text-[clamp(1.5rem,5vw,2.25rem)] text-primary">辛明泽 同学</h2>
          <p class="mt-2 text-lg">恭贺考入 <span class="font-semibold text-primary">东北大学</span></p>
          <div class="mt-4 flex flex-wrap justify-center md:justify-start gap-4">
            <span class="px-3 py-1 bg-primary/10 text-primary rounded-full text-sm">金榜题名</span>
            <span class="px-3 py-1 bg-secondary/10 text-secondary rounded-full text-sm">前程似锦</span>
          </div>
        </div>
      </div>
    </section>

    <!-- 邀请信息 -->
    <section class="max-w-3xl mx-auto bg-white/80 backdrop-blur-sm rounded-2xl shadow-xl p-6 md:p-10 mb-12">
      <h3 class="font-serif font-bold text-[clamp(1.25rem,4vw,1.75rem)] text-primary text-center mb-8 relative">
        <span class="relative z-10">诚挚邀请</span>
        <span class="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 w-3/4 h-3 bg-primary/20 rounded-full -z-0"></span>
      </h3>
      
      <div class="space-y-6">
        <p class="text-center leading-relaxed">
          谨定于公元2025年8月16日（星期六）下午4:30，在王厚元饺子（建大店）举行升学喜宴，
          恭请您及家人届时拨冗光临，共同分享这份喜悦。
        </p>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mt-8">
          <div class="flex items-start gap-4 p-4 bg-primary/5 rounded-xl">
            <div class="w-10 h-10 rounded-full bg-primary/20 flex items-center justify-center flex-shrink-0">
              <i class="fa fa-calendar text-primary text-xl"></i>
            </div>
            <div>
              <h4 class="font-medium text-lg">时间</h4>
              <p class="text-dark/80">2025年8月16日（星期日）</p>
              <p class="text-dark/80">下午4:30 准时开席</p>
            </div>
          </div>
          
          <div class="flex items-start gap-4 p-4 bg-primary/5 rounded-xl">
            <div class="w-10 h-10 rounded-full bg-primary/20 flex items-center justify-center flex-shrink-0">
              <i class="fa fa-map-marker text-primary text-xl"></i>
            </div>
            <div>
              <h4 class="font-medium text-lg">地点</h4>
              <p class="text-dark/80">王厚元饺子（建大店）</p>
              <p class="text-dark/80">辽宁省沈阳市铁西区建设中路52号1002号</p>
            </div>
          </div>
          
          <div class="flex items-start gap-4 p-4 bg-primary/5 rounded-xl">
            <div class="w-10 h-10 rounded-full bg-primary/20 flex items-center justify-center flex-shrink-0">
              <i class="fa fa-user text-primary text-xl"></i>
            </div>
            <div>
              <h4 class="font-medium text-lg">邀请人</h4>
              <p class="text-dark/80">辛志国 王娓</p>
              <p class="text-dark/80">携 辛明泽 敬邀</p>
            </div>
          </div>
          
          <div class="flex items-start gap-4 p-4 bg-primary/5 rounded-xl">
            <div class="w-10 h-10 rounded-full bg-primary/20 flex items-center justify-center flex-shrink-0">
              <i class="fa fa-phone text-primary text-xl"></i>
            </div>
            <div>
              <h4 class="font-medium text-lg">联系电话</h4>
              <p class="text-dark/80">138-4040-8727</p>
              <p class="text-dark/80">138-4040-7765</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 倒计时 -->
    <section class="max-w-3xl mx-auto bg-white/80 backdrop-blur-sm rounded-2xl shadow-xl p-6 md:p-10 mb-12">
      <h3 class="font-serif font-bold text-[clamp(1.25rem,4vw,1.75rem)] text-primary text-center mb-6">距离喜宴还有</h3>
      
      <div id="countdown" class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6 text-center">
        <div class="bg-primary/10 rounded-xl p-3 md:p-5">
          <div id="days" class="text-[clamp(1.5rem,5vw,2.5rem)] font-bold text-primary">00</div>
          <div class="text-sm md:text-base mt-1">天</div>
        </div>
        <div class="bg-primary/10 rounded-xl p-3 md:p-5">
          <div id="hours" class="text-[clamp(1.5rem,5vw,2.5rem)] font-bold text-primary">00</div>
          <div class="text-sm md:text-base mt-1">时</div>
        </div>
        <div class="bg-primary/10 rounded-xl p-3 md:p-5">
          <div id="minutes" class="text-[clamp(1.5rem,5vw,2.5rem)] font-bold text-primary">00</div>
          <div class="text-sm md:text-base mt-1">分</div>
        </div>
        <div class="bg-primary/10 rounded-xl p-3 md:p-5">
          <div id="seconds" class="text-[clamp(1.5rem,5vw,2.5rem)] font-bold text-primary">00</div>
          <div class="text-sm md:text-base mt-1">秒</div>
        </div>
      </div>
    </section>

    <!-- 地图 -->
    <section class="max-w-3xl mx-auto bg-white/80 backdrop-blur-sm rounded-2xl shadow-xl p-6 md:p-10 mb-12">
      <h3 class="font-serif font-bold text-[clamp(1.25rem,4vw,1.75rem)] text-primary text-center mb-6">宴会地点</h3>
      
      <div class="rounded-xl overflow-hidden h-64 md:h-80 relative shadow-md">
        <!-- 这里使用示例图片代替实际地图 -->
        <img src="D:\邀请函资源\Restaurant.jpg" alt="宴会地点地图" class="w-full h-full object-cover">
        <div class="absolute inset-0 flex items-center justify-center">
          <a href="https://map.qq.com/?addr=%E8%BE%BD%E5%AE%81%E7%9C%81%E6%B2%88%E9%98%B3%E5%B8%82%E9%93%81%E8%A5%BF%E5%8C%BA%E5%BB%BA%E8%AE%BE%E4%B8%AD%E8%B7%AF52%E5%8F%B71002%E5%8F%B7&isopeninfowin=1&markertype=1&name=%E7%8E%8B%E5%8E%9A%E5%85%83%E9%A5%BA%E5%AD%90%28%E5%BB%BA%E5%A4%A7%E5%BA%97%29&pointx=123.355103&pointy=41.801804&ref=WeChat&type=marker" target="_blank" class="bg-primary hover:bg-primary/90 text-white px-6 py-3 rounded-full font-medium transition-all duration-300 shadow-lg hover:shadow-xl transform hover:-translate-y-1">
            <i class="fa fa-map-o mr-2"></i> 查看地图导航
          </a>
        </div>
      </div>
    </section>


  <!-- 页脚 -->
  <footer class="bg-primary/10 py-8">
    <div class="container mx-auto px-4 text-center">
      <p class="text-dark/70 mb-4">感谢您的光临与祝福</p>
      <div class="flex justify-center gap-6 mb-6">
        <a href="tel:13840408727" class="text-primary hover:text-primary/80 transition-colors">
          <i class="fa fa-phone text-xl"></i>
        </a>
          <i class="fa fa-envelope text-xl"></i>
        </a>
      </div>
    </div>
  </footer>

  <!-- 回到顶部按钮 -->
  <button id="backToTop" class="fixed bottom-8 right-8 bg-primary text-white w-12 h-12 rounded-full flex items-center justify-center shadow-lg opacity-0 invisible transition-all duration-300 hover:bg-primary/90">
    <i class="fa fa-arrow-up"></i>
  </button>

  <script>
    // 页面加载完成后执行
    document.addEventListener('DOMContentLoaded', function() {
      // 隐藏加载动画
      setTimeout(() => {
        const loader = document.getElementById('loader');
        loader.classList.add('opacity-0', 'pointer-events-none');
        setTimeout(() => {
          loader.style.display = 'none';
        }, 500);
      }, 1000);

      // 倒计时功能
      function updateCountdown() {
        // 升学宴日期：2025年8月16日 16:30
        const eventDate = new Date('2025-08-16T16:30:00').getTime();
        const now = new Date().getTime();
        const distance = eventDate - now;

        // 计算时间差
        const days = Math.floor(distance / (1000 * 60 * 60 * 24));
        const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
        const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
        const seconds = Math.floor((distance % (1000 * 60)) / 1000);

        // 更新DOM
        document.getElementById('days').innerText = days.toString().padStart(2, '0');
        document.getElementById('hours').innerText = hours.toString().padStart(2, '0');
        document.getElementById('minutes').innerText = minutes.toString().padStart(2, '0');
        document.getElementById('seconds').innerText = seconds.toString().padStart(2, '0');
      }

      // 初始化倒计时并每秒更新
      updateCountdown();
      setInterval(updateCountdown, 1000);

      // RSVP表单提交
      const rsvpForm = document.getElementById('rsvpForm');
      const successMessage = document.getElementById('successMessage');

      rsvpForm.addEventListener('submit', function(e) {
        e.preventDefault();
        
        // 在实际应用中，这里会发送数据到服务器
        // 这里仅做前端演示
        rsvpForm.classList.add('opacity-0');
        setTimeout(() => {
          rsvpForm.style.display = 'none';
          successMessage.classList.remove('hidden');
          // 添加淡入动画
          setTimeout(() => {
            successMessage.classList.add('opacity-100');
          }, 10);
        }, 500);
      });

      // 回到顶部按钮
      const backToTopButton = document.getElementById('backToTop');
      
      window.addEventListener('scroll', () => {
        if (window.pageYOffset > 300) {
          backToTopButton.classList.remove('opacity-0', 'invisible');
          backToTopButton.classList.add('opacity-100', 'visible');
        } else {
          backToTopButton.classList.remove('opacity-100', 'visible');
          backToTopButton.classList.add('opacity-0', 'invisible');
        }
      });
      
      backToTopButton.addEventListener('click', () => {
        window.scrollTo({
          top: 0,
          behavior: 'smooth'
        });
      });

      // 添加滚动动画
      const animateOnScroll = () => {
        const elements = document.querySelectorAll('section');
        
        elements.forEach(element => {
          const elementPosition = element.getBoundingClientRect().top;
          const windowHeight = window.innerHeight;
          
          if (elementPosition < windowHeight * 0.85) {
            element.classList.add('opacity-100', 'translate-y-0');
            element.classList.remove('opacity-0', 'translate-y-10');
          }
        });
      };
      
      // 初始设置
      document.querySelectorAll('section').forEach(section => {
        section.classList.add('transition-all', 'duration-1000', 'opacity-0', 'translate-y-10');
      });
      
      // 首次加载时执行一次
      setTimeout(animateOnScroll, 500);
      
      // 滚动时执行
      window.addEventListener('scroll', animateOnScroll);
    });
  </script>
</body>
</html>
