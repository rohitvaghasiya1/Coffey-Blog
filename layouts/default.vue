<template>
  <div class="page">
    <!-- <div class="lm-animated-bg"></div> -->

    <!-- Loading animation -->
    <!-- <div class="preloader">
      <div class="preloader-animation">
        <div class="preloader-spinner">
        </div>
      </div>
    </div> -->
    <!-- /Loading animation -->
    <!-- Scroll To Top Button -->
      <div class="lmpixels-scroll-to-top"><i class="lnr lnr-chevron-up"></i></div>
    <!-- /Scroll To Top Button -->
    <div class="page-scroll">
      <div id="page_container" class="page-container bg-move-effect" data-animation="transition-flip-in-right">
        <Header />
        <!-- Start of Main --->
        <div id="main" class="site-main">
          <nuxt />
        </div>   
    </div>
    </div> 
    <Footer />
  </div>
</template>