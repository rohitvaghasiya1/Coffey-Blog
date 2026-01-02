<template>
  <main>
    <div id="main-content" class="single-page-content">
            <div id="primary" class="content-area">
              <div id="content" class="page-content site-content" role="main">

                <article class="post">

                  <header class="entry-header">
                    <div class="entry-meta entry-meta-top">
                      <span><a href="#" rel="category tag">{{ post.category }}</a></span>
                    </div><!-- .entry-meta -->

                    <h2 class="entry-title">{{ post.title }}</h2>
                  </header><!-- .entry-header -->

                  <div class="post-thumbnail">
                    <img
                        v-if="post.cover"
                        class="cover-image"
                        :src="post.cover"
                        :alt="post.title"
                        :title="post.title"
                      >
                  </div>

                  <div class="post-content">
                    <div class="entry-content">
                      
                      <nuxt-content :document="post" />

                    </div><!-- .entry-content -->

                    <div class="post-tags">
                      <span class="tags">
                        <a href="#" rel="tag">Introduction</a>
                        <a href="#" rel="tag">Lucas Coffey</a>
                        <a href="#" rel="tag">Data</a>
                        <a href="#" rel="tag">AWS</a>
                      </span>
                    </div>
                  </div>
                </article>
              </div>
            </div>
          </div>
  </main>
</template>

<script>
export default {
  async asyncData({ $content, params, error }) {
    let post;
    try {
      post = await $content("blog", params.blog).fetch();
    } catch (e) {
      error({ message: "Blog post not found" });
    }
    return { post };
  },
  methods: {
    formatDate(dateString) {
      const date = new Date(dateString)
      return date.toLocaleDateString(process.env.lang) || ''
    }
  }
}
</script>
