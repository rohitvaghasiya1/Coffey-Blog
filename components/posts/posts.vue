<template>
  <div v-if="posts.length > 0" class="blog-masonry three-columns clearfix">
    <div class="item"
      v-for="(post, index) in posts"
      :key="index"
    >
     <template v-if="postType === 'blog'">
            <div class="blog-card">
              <div class="media-block">
                  <div class="category">
                      <a v-on:click="redirectToBlog(post)" class="btn"
                          title="Hello World">{{ post.category }}</a>
                  </div>
                  <a v-on:click="redirectToBlog(post)" class="cursor-pointer">
                      <img
                        v-if="post.cover"
                        class="cover-image"
                        :src="post.cover"
                        :alt="post.title"
                        :title="post.title"
                      >
                      <div class="mask"></div>
                  </a>
              </div>
              <div class="post-info">
                  <div class="post-date">{{formatDate(post.publishDate)}}</div>
                  <a v-on:click="redirectToBlog(post)" title="Hello World" class="cursor-pointer" ><h4 class="blog-item-title">{{ post.title }}</h4></a>
              </div>
          </div>
        </template>
    </div>
  </div>
  <div v-else-if="loading" class="cards">
    <div v-for="placeholder in placeholderClasses" :key="placeholder.id" class="card">
      <content-placeholders :rounded="true" :class="placeholder">
        <content-placeholders-heading />
      </content-placeholders>
    </div>
  </div>
  <p v-else class="max-w-5xl mx-auto">
    {{ amount > 1 ? 'Posts not found' : 'Post not found' }}
  </p>
</template>

<script>
  export default {
    name: 'Posts',
    props: {
      postType: {
        type: String,
        default: 'blog',
        validator: (val) => ['blog'].includes(val),
      },
      amount: { // ? https://content.nuxtjs.org/fetching#limitn
        type: Number,
        default: 10,
        validator: (val) => val >= 0 && val < 100,
      },
      skip: {
        type: Number,
        default: 0,
        validator: (val) => val >= 0 && val < 1000,
      },
      sortBy: { // ? https://content.nuxtjs.org/fetching#sortbykey-direction
        type: Object,
        default: () => ({
          key: 'publishDate',
          direction: 'desc' // you probably want 'asc' here
        }),
        validator: (obj) => typeof obj.key === 'string' && typeof obj.direction === 'string',
      }
    },
    data() {
      return {
        posts: [],
        loading: true,
      }
    },
    computed: {
      placeholderClasses() {
        const classes = ['w-full','w-2/3','w-5/6'];
        return [...Array.from({ length: this.amount }, (v, i) => classes[i % classes.length])]; // repeats classes after one another
      }
    },
    async mounted() {
      this.loading = true;
      this.posts = await this.fetchPosts();
      this.loading = false;
    },
    methods: {
      formatDate(dateString) {
       let date = new Date(dateString)
      const options = {
        year: 'numeric',
        month: 'short',
        day: 'numeric'
      }
      return date.toLocaleDateString('en-en', options)
      },
      redirectToBlog(post){
        if (post.link===undefined || post.link==='') {
          this.$router.push('/'+this.postType+'/'+post.slug); 
        }
        else{
          window.open(
          post.link,'_blank');
        }
        
      },
      async fetchPosts(
          postType = this.postType,
          amount = this.amount,
          sortBy = this.sortBy,
          skipNo = this.skip,
        ) {
        return this.$content(postType)
          .sortBy(sortBy.key, sortBy.direction)
          .limit(amount)
          .skip(skipNo)
          .fetch()
          .catch((err) => {
            error({ statusCode: 404, message: amount > 1 ? 'Posts not found' : 'Post not found' })
          });
      }
    },
  }
</script>
<style scoped>

.blog-card .media-block img {
    transition: all .3s ease-in-out;
}
.blog-masonry {
    display: flex;
    flex-wrap: wrap;
}
.blog-masonry.three-columns .item {
    width: 33.333333%;
    padding: 0 1em 2em;
    flex-basis: 33.333333%;
    max-width: 33.333333%;
}
@media(max-width:991px){
  .blog-masonry.three-columns .item {
    width: 50%;
    flex-basis: 50%;
    max-width: 50%;
  }
  .blog-card .media-block img {
      min-height: 287px;
  }
}
@media(max-width:768px){
  .blog-masonry.three-columns .item {
    width: 100%;
    flex-basis: 100%;
    max-width: 100%;
  }
   .blog-card .media-block img {
    min-height: auto;
    width: 100%;
  }
}
</style>