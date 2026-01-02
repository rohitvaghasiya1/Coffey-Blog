<template>
  <main>
    <div id="main-content" class="single-page-content">
      <div id="primary" class="content-area">
          <div class="page-title">
              <h1>Blog</h1>
              <div class="page-subtitle">
                  <h4>CoffeyBlog</h4>
              </div>
          </div>
          <div id="content" class="page-content site-content single-post" role="main">
            <!-- Blog Post 1 -->
            <div class="row">
                <div class=" col-xs-12 col-sm-12 ">
                    <posts post-type="blog" :amount="6" :skip="skipNo" />
                    <!-- <a class="btn btn-primary" href="#">See All Posts</a> -->
                </div>
            </div>
        </div>
      </div>
      <nuxt-link v-if="notFirstPage" :to="prevPage" class="btn btn-primary">« Prev Page</nuxt-link>
      <nuxt-link v-if="postLength > 0" :to="nextPage" class="btn btn-primary">Next Page »</nuxt-link>
    </div>

  </main>
</template>

<script>
export default {
  data() {
    return {
        skipNo :(this.$route.params.num -1) * (6),
    }
  },  
  async asyncData({  params, $content, error }) {
    let posts;
    let skipNo = (params.num -1) * (6)
    try {
      posts = await $content("blog")
      .skip(skipNo)
      .sortBy('publishDate', 'desc')
      .limit(6)      
      .fetch();
    } catch (e) {
      error({ message: "Blogs not found" });
    }
    let totalPost = await $content("blog").fetch();
    let postLength = totalPost.length - params.num*6
    return { posts, postLength};
  },
  
  computed: {
    notFirstPage() {
      return +this.$route.params.num > 1;
    },
    prevPage() {
      if (this.$route.params.num === "6") return "/blog/";
      return "/blog/page/" + (+this.$route.params.num - 1);
    },
    nextPage() {
      return "/blog/page/" + (+this.$route.params.num + 1);
    },
    start() {
      return (+this.$route.params.num - 1) * 20 + 1;
    },
  },  
}
</script>
