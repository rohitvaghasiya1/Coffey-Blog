<template>
  <div v-if="portfolios.length > 0" class="portfolio-grid three-columns shuffle">    
     <template v-for="(portfolio, index) in portfolios">
       <figure class="item standard" data-groups='["category_all", "category_detailed, category_github"]' v-if="checkCategory('[category_github]',portfolio.category)">
          <div class="portfolio-item-img">
              <img :src="portfolio.cover" alt="" title="" />
              <a :href="portfolio.links"></a>
          </div>
          <i class="far fa-file-alt"></i>
          <h4 class="name"></h4>
          <span class="category">{{getCategoryText(portfolio.category)}}</span>
      </figure>
      <!-- Portfolio Item Youtube Video -->
        <figure class="item lbvideo" data-groups='["category_all", "category_video", "category_youtube-video"]' v-if="checkCategory('[category_youtube-video,category_video]',portfolio.category)">
            <div class="portfolio-item-img">
                <img :src="portfolio.cover" alt="YouTube Video 2" title="" />
                <a :href="portfolio.link" class="lightbox mfp-iframe" title="YouTube Video 2"></a>
            </div>
            <i class="fab fa-youtube"></i>
            <h4 class="name">{{portfolio.name}}</h4>
            <span class="category">{{getCategoryText(portfolio.category)}}</span>
        </figure>
        <!-- /Portfolio Item Youtube Video -->
        <figure class="item lbimage" data-groups='["category_all", "category_dashboard"]' v-if="checkCategory('[category_dashboard]',portfolio.category)">
            <div class="portfolio-item-img">
                <img :src="portfolio.cover" alt="Dashboard 2" title="" />
                <a class="lightbox" title="Dashboard 2" :href="portfolio.link"></a>
            </div>
            <i class="fa fa-image"></i>
            <h4 class="name">{{portfolio.name}}</h4>
            <span class="category">{{getCategoryText(portfolio.category)}}</span>
        </figure>
        <figure class="item direct" data-groups='["category_all", "category_blog"]' v-if="checkCategory('[category_blog]',portfolio.category)">
            <div class="portfolio-item-img">
                <img :src="portfolio.cover" alt="Blog" title="" />
                <a target="_blank" :href="portfolio.link"></a>
            </div>
            <i class="fa fa-link"></i>
            <h4 class="name">{{portfolio.name}}</h4>
            <span class="category">{{getCategoryText(portfolio.category)}}</span>
        </figure>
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
</template>

<script>
  export default {
    name: 'Portfolios',
    props: {
      postType: {
        type: String,
        default: 'portfolio',
        validator: (val) => ['portfolio'].includes(val),
      },
      sortBy: { // ? https://content.nuxtjs.org/fetching#sortbykey-direction
        type: Object,
        default: () => ({
          key: 'slug',
          direction: 'asc' // you probably want 'asc' here
        }),
        validator: (obj) => typeof obj.key === 'string' && typeof obj.direction === 'string',
      }
    },
    data() {
      return {
        portfolios: [],
        loading: true,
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
      this.portfolios = await this.fetchPortfolios();
      this.loading = false;
    },
    methods: {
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
      redirectToBlog(post){
        this.$router.push('/'+this.postType+'/'+post.slug); 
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
