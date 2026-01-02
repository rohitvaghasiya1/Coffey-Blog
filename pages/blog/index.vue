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
                    <posts post-type="blog" :amount="6" :skip="0"/>
                    <!-- <a class="btn btn-primary" href="#">See All Posts</a> -->
                </div>
            </div>
        </div>
      </div>
      <nuxt-link to="/blog/page/2" class="btn btn-primary">Next Page »</nuxt-link>
    </div>

  </main>
</template>

<script>
export default {
  async asyncData({ $content, error }) {
    let posts;
    try {
      posts = await $content("blog").sortBy('publishDate', 'desc').fetch();
    } catch (e) {
      error({ message: "Blogs not found" });
    }
    return { posts };
  },
}
</script>
