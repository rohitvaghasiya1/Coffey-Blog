<template>
    <main>
        <div id="main-content" class="single-page-content">
            <div id="primary" class="content-area">
                <div class="page-title">
                    <h1>Portfolio</h1>
                    <div class="page-subtitle">
                        <h4> My Works</h4>
                    </div>
                </div>
                <div id="content" class="page-content site-content single-post" role="main">
                    <div class="row">
                        <div class=" col-xs-12 col-sm-12 ">
                            <!-- Portfolio Content -->
                            <div id="portfolio_content_q" class="portfolio-content">
                                <ul class="portfolio-filters">
                                    <li :class="selectedCategory ==='category_all' ? 'active':''" >
                                        <a class="filter btn btn-sm btn-link" data-group="category_all" @click="filterCategory('category_all')">All</a>
                                    </li>
                                    <li :class="selectedCategory ==='category_blog' ? 'active':''">
                                        <a class="filter btn btn-sm btn-link" data-group="category_blog" @click="filterCategory('category_blog')">Blog</a>
                                    </li>
                                    <li :class="selectedCategory ==='category_github' ? 'active':''">
                                        <a class="filter btn btn-sm btn-link" data-group="category_github" @click="filterCategory('category_github')">GitHub</a>
                                    </li>
                                    <li :class="selectedCategory ==='category_dashboard' ? 'active':''">
                                        <a class="filter btn btn-sm btn-link" data-group="category_dashboard" @click="filterCategory('category_dashboard')">Dashboard</a>
                                    </li>
                                    <li :class="selectedCategory ==='[category_youtube-video,category_video]' ? 'active':''">
                                        <a class="filter btn btn-sm btn-link" data-group="category_youtube-video" @click="filterCategory('[category_youtube-video,category_video]')"> YouTube                                            
                                        </a>
                                    </li>
                                </ul>
                                <!-- Portfolio Grid -->
                                <!-- <portfolios post-type="portfolio" /> -->
                                <!-- /Portfolio Content -->
                                <div v-if="portfolios.length > 0" class="portfolio-grid three-columns shuffle d-flex flex-wrap">
                                    <template v-for="(portfolio, index) in portfolios">
                                         <!-- Portfolio Item github Video -->
                                        <figure class="item standard" data-groups='["category_all", "category_detailed, category_github"]' v-if="checkCategory('[category_github]',portfolio.category)">
                                            <div class="portfolio-item-img">
                                                <img :src="portfolio.cover" alt="" title="" />
                                                <a :href="portfolio.links" target="_blank"></a>
                                            </div>
                                            <i class="far fa-file-alt"></i>
                                            <h4 class="name"></h4>
                                            <span class="category">{{getCategoryText(portfolio.category)}}</span>
                                        </figure>
                                        <!-- Portfolio Item github Video -->
                                        
                                        <!-- Portfolio Item Youtube Video -->
                                        <figure class="item lbvideo" data-groups='["category_all", "category_video", "category_youtube-video"]' v-if="checkCategory('[category_youtube-video,category_video]',portfolio.category)">
                                            <div class="portfolio-item-img">
                                                <img :src="portfolio.cover" alt="YouTube Video 2" title="" />
                                                <a :href="portfolio.links[0]" class="lightbox mfp-iframe" title="YouTube Video 2"></a>
                                            </div>
                                            <i class="fab fa-youtube"></i>
                                            <h4 class="name">{{portfolio.name}}</h4>
                                            <span class="category">{{getCategoryText(portfolio.category)}}</span>
                                        </figure>
                                        <!-- /Portfolio Item Youtube Video -->

                                        <!-- Portfolio Item Dashboard Video -->
                                        <figure class="item lbimage" data-groups='["category_all", "category_dashboard"]' v-if="checkCategory('[category_dashboard]',portfolio.category)">
                                            <div class="portfolio-item-img">
                                                <img :src="portfolio.cover" alt="Dashboard 2" title="" />
                                                <a class="lightbox" title="Dashboard 2" :href="portfolio.cover"></a>
                                            </div>
                                            <i class="fa fa-image"></i>
                                            <h4 class="name">{{portfolio.name}}</h4>
                                            <span class="category">{{getCategoryText(portfolio.category)}}</span>
                                        </figure>
                                        <!-- Portfolio Item Dashboard Video -->

                                        <!-- Portfolio Item blog Video -->
                                        <figure class="item direct" data-groups='["category_all", "category_blog"]' v-if="checkCategory('[category_blog]',portfolio.category)">
                                            <div class="portfolio-item-img">
                                                <img :src="portfolio.cover" alt="Blog" title="" />
                                                <a target="_blank" :href="portfolio.links"></a>
                                                <a :href="portfolio.links[0]" target="_blank"></a>

                                            </div>
                                            <i class="fa fa-link"></i>
                                            <h4 class="name">{{portfolio.name}}</h4>
                                            <span class="category">{{getCategoryText(portfolio.category)}}</span>
                                        </figure>
                                        <!-- Portfolio Item blog Video -->
                                    </template>
                                </div>
                                <div v-else-if="loading" class="cards">
                                    <div v-for="placeholder in placeholderClasses" :key="placeholder.id" class="card">
                                        <content-placeholders :rounded="true" :class="placeholder">
                                            <content-placeholders-heading />
                                        </content-placeholders>
                                    </div>
                                </div>
                                <p v-else class="max-w-5xl mx-auto">
                                    {{ amount > 1 ? 'Portfolio not found' : 'Portfolio not found' }}
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </main>
</template>
<script>
export default {
  async asyncData({ $content, error }) {
    let portfolios;
    try {
      portfolios = await $content("portfolio").sortBy("publishDate", "desc").fetch();
    } catch (e) {
      error({ message: "Portfolio not found" });
    }
    return { portfolios };
  },
  data() {
      return {
        portfolios: [],
        loading: true,
        postType:'portfolio',
        sortBy: { 
          key: 'publishDate',
          direction: 'desc'
        },
        originalPortfolios: [],
        selectedCategory:'category_all'
      }
    },
    computed: {
      placeholderClasses() {
        const classes = ['w-full','w-2/3','w-5/6'];
        return [...Array.from({ length: this.amount }, (v, i) => classes[i % classes.length])]; // repeats classes after one another
      },      
      
    },
    async mounted() {
      this.loading = true;
      this.originalPortfolios = await this.fetchPortfolios();
      this.portfolios = this.originalPortfolios
      this.loading = false;
    },
    methods: {
      filterCategory(selected_category){
          let vm = this
          console.log(selected_category);
          vm.selectedCategory = selected_category
          if (selected_category==='category_all') {
              vm.portfolios = vm.originalPortfolios
              return
          }
          
          let filterArray = vm.originalPortfolios.filter(function(portfolio){
              let categories = portfolio.category
              return vm.checkCategory(selected_category,categories)      
            })
         this.portfolios = filterArray
      },
      checkCategory(selected_category,categories){
        let isExist = false
        categories.forEach(category => {
          if (selected_category.includes(category.categorySlug)) {
            isExist = true
          }
          if (isExist) {
            return isExist
          }
        });
        return isExist;
      },
      getCategoryText(categories){
        let allCategory = []
        categories.forEach(category => {
          allCategory.push( category.categoryName )
        })
        return allCategory.toString()
      },
      formatDate(dateString) {
        const date = new Date(dateString)

        return date.toLocaleDateString(process.env.lang) || ''
      },
      async fetchPortfolios(
          postType = this.postType,
          sortBy = this.sortBy,
        ) {
        return this.$content(postType)
          .sortBy(sortBy.key, sortBy.direction)
          .fetch()
          .catch((err) => {
            error({ statusCode: 404, message: amount > 1 ? 'Portfolio not found' : 'Portfolio not found' })
          });
      }
    },
}
</script>