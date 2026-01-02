<template>
  <div id="main-content" class="single-page-content">
    <div id="primary" class="content-area">
      <div class="page-title">
        <h1>Contact</h1>
        <div class="page-subtitle">
          <h4> Get in Touch</h4>
        </div>
      </div>
      <div class="copyblog_content_block text-center">
        <div class="copyblog-title">
          <h3>CoffeyBlog</h3>
        </div>
        <div class="copyblog-inner-block">
          <ul class="d-flex justify-content-center m-0 p-0">
            <li><p>Lucas Coffey</p></li>
            <li><p>Data Enginner</p></li>
            <li><p>Data Architect</p></li>
            <li><p>MLOps</p></li>
          </ul>
        </div>
        <div class="social-block">
          <ul class="d-sm-flex d-block justify-content-center align-items-center">
            <li>
              <div class="social-inner-block text-center">
                <a href="mailto:lucascoffey@gmail.com">
                  <div class="icon">
                    <i class="fas fa-envelope mail default-h-w d-flex justify-content-center align-items-center m-auto"></i>
                  </div>
                  <span class="d-block"><p>lucascoffey@gmail.com</p></span>
                </a>
              </div>
            </li>
            <li>
              <div class="social-inner-block text-center">
                <a href="https://www.linkedin.com/in/lucascoffey/" target="_blank">
                  <div class="icon">
                    <i class="fab fa-linkedin-in linkedin default-h-w d-flex justify-content-center align-items-center m-auto"></i>
                  </div>
                  <span class="d-block"><p>CoffeyBlog</p></span>
                </a>
              </div>
            </li>
            <li>
              <div class="social-inner-block text-center">
                <a href="https://twitter.com/CoffeyBlog" target="_blank">
                  <div class="icon">
                    <i class="fab fa-twitter twitter default-h-w d-flex justify-content-center align-items-center m-auto"></i>
                  </div>
                  <span class="d-block"><p>LucasCoffey</p></span>
                </a>
              </div>
            </li>
          </ul>
        </div>
      </div>
      <div id="content" class="page-content site-content single-post" role="main">
        <div class="row">
          <!-- <div class=" col-xs-12 col-sm-4 ">
            <div id="info_list_1" class="info-list-w-icon">
              <div class="info-block-w-icon">
                <div class="ci-icon">
                  <i class="linecons linecons-user"></i>
                </div>
                <div class="ci-text">
                  <h4>LinkedIn</h4>
                  <p><a href="https://www.linkedin.com/in/lucascoffey/">LucasCoffey</a> </p>
                </div>
              </div>
              <div class="info-block-w-icon">
                <div class="ci-icon">
                  <i class="linecons linecons-location"></i>
                </div>
                <div class="ci-text">
                  <h4>GitHub</h4>
                  <p><a href="https://github.com/CoffeyBlog">CoffeyBlog</a></p>
                </div>
              </div>
              <div class="info-block-w-icon">
                <div class="ci-icon">
                  <i class="linecons linecons-mail"></i>
                </div>
                <div class="ci-text">
                  <h4>Contact</h4>
                  <a href="mailto:LucasCoffey@gmail.com"><p>LucasCoffey@gmail.com</p></a>
                </div>
              </div>
            </div>
          </div> -->
          <div class=" col-xs-12 col-sm-8 m-auto">
            <div class="block-title">
              <h2>How Can I Help You?</h2>
            </div>
            <form id="contact_form" name="contact" class="contact-form" method="post" data-netlify="true" data-netlify-honeypot="bot-field" @submit.prevent="handleSubmit">
              <div class="messages"></div>
              <div class="controls two-columns">
                <div class="fields clearfix">
                  <div class="left-column">
                    <div class="form-group form-group-with-icon">
                      <input type="hidden" name="form-name" value="contact" />
                      <input id="form_name" v-model="form.name" type="text" name="name" class="form-control" placeholder="Full Name" required="required" data-error="Name is required.">
                      <div class="form-control-border"></div>
                      <div class="help-block with-errors"></div>
                    </div>
                    <div class="form-group form-group-with-icon">
                      <input id="form_email" v-model="form.email" type="email" name="email" class="form-control" placeholder="Email Address" required="required" data-error="Valid email is required.">
                      <div class="form-control-border"></div>
                      <div class="help-block with-errors"></div>
                    </div>
                    <div class="form-group form-group-with-icon">
                      <input id="form_name" v-model="form.subject" type="text" name="subject" class="form-control" placeholder="Subject" required="required" data-error="Subject is required.">
                      <div class="form-control-border"></div>
                      <div class="help-block with-errors"></div>
                    </div>
                  </div>
                  <div class="right-column">
                    <div class="form-group form-group-with-icon">
                      <textarea id="form_message" v-model="form.message" name="message" class="form-control" placeholder="Message" rows="7" required="required" data-error="Please, leave me a message."></textarea>
                      <div class="form-control-border"></div>
                      <div class="help-block with-errors"></div>
                    </div>
                  </div>
                </div>
                <!-- <div class="g-recaptcha" data-sitekey="6LdqmCAUAAAAAMMNEZvn6g4W5e0or2sZmAVpxVqI"></div> -->
                <div data-netlify-recaptcha="true"></div>
                <input type="submit" class="button btn-send disabled" value="Send message">
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  name: "QAForm",
  data () {
    return {
      form: {
        name: '',
        email:'',
        subject:'',
        message:''
      }
    }
  },
  methods: {
    handleSubmit () {
      // let validate = $('#contact_form').validator();
      console.log(this.form);
      $('#contact_form')[0].reset()
      this.form ={}
    }
  }
}
</script>
<style scoped>
  .copyblog-title h3{font-size: 60px; color: #000; font-weight: bolder;}
  .copyblog-inner-block ul li { list-style-type: none; padding: 0px 10px; border-left: 2px solid #b1afaf;}
  .copyblog-inner-block ul li:first-child{border-left: 0;}
  .copyblog-inner-block {padding-bottom: 40px;}
  .copyblog-inner-block p {font-size: 17px;line-height: 18px; margin: 0; color: #b1afaf;}
  .social-block ul li{list-style-type: none;}
  .default-h-w {  height: 70px;  width: 70px; border-radius: 100%; font-size: 40px;}
  .social-block ul {padding: 0;display: flex; justify-content: center;}
  .linkedin{background-color: #4a86c5; color: #fff;border: 1px solid #4a86c5; transition: all .5s;}
  .linkedin:hover{transition: all .5s; background-color: #fff; color: #4a86c5;}
  .mail { color: #fad2e0; background-color: #d581a1; border: 1px solid #d581a1;transition: all .5s;}
  .mail:hover{transition: all .5s; background-color: #fff; color: #d581a1;}
  .twitter{background-color: #1b9df0;color: #fff; border: 1px solid #1b9df0;transition: all .5s;}
  .twitter:hover{transition: all .5s; background-color: #fff; color: #1b9df0;}
  .social-inner-block span p { font-size: 14px;  padding-top: 15px; margin: 0;}
  .social-block ul li { list-style-type: none; padding-left: 30px; flex-basis: 33.33%;}
  .social-block ul li:first-child {padding-left: 0px;}
  .social-block { max-width: 500px; margin: auto; padding-bottom: 50px;}
  @media(max-width:575px){
    .copyblog-inner-block ul li{padding: 0px 7px;}
    .copyblog-inner-block{padding-bottom: 30px;}
    .copyblog-inner-block p{font-size: 14px;}
    .copyblog-title h3{font-size: 40px;}
    .social-block ul li{padding-left: 0; flex-basis: 100%; padding-bottom: 20px;}
    .social-block{max-width: 100%;padding-bottom: 30px;}
    .social-inner-block span p{padding-top: 10px;}
  }
  @media(max-width:480px){
    .copyblog-title h3{font-size: 35px;}
    .copyblog-inner-block ul li { padding: 0px 3px; border-left: 1px solid #b1afaf;}
    .copyblog-inner-block p {  font-size: 11px;  line-height: 11px;}
    .default-h-w { height: 60px;width: 60px;font-size: 30px;}
  }
</style>