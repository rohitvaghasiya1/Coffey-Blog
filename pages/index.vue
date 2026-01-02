<template>
  <main>
    <div id="main-content" class="single-page-content">
      <div id="primary" class="content-area">
        <div id="content" class="page-content site-content single-post" role="main">
          <!-- Home Page Top Part -->
          <div class="row">
            <div class=" col-xs-12 col-sm-12">
              <div class="home-content">
                <div class="row flex-v-align">
                  <div class="col-sm-12 col-md-5 col-lg-5">
                    <div class="home-photo">
                      <div class="hp-inner" style="background-image: url(./img/main_photo.jpg);">
                      </div>
                    </div>
                  </div>
                  <div class="col-sm-12 col-md-7 col-lg-7">
                    <div class="home-text hp-left">
                       <div>
                        <VueSlickCarousel v-bind="settings">
                          <div class="item">
                            Cloud-Native Data Architecture
                          </div>
                          <div class="item">
                              Cloud-Native Data Engineering
                          </div>
                          <div class="item">
                              Cloud-Native Data Science
                          </div>
                          <div class="item">
                              Cloud-Native Machine Learning
                          </div>
                          <div class="item">
                              AWS Advocate
                          </div>
                          <div class="item">
                              Veterans Advocate
                          </div>
                        </VueSlickCarousel>
                      </div>
                      <h1>Lucas Coffey</h1>
                      <p>Cloud-Native Data Architect & Cloud-Native Data Engineer building
                        Enterprise Data Pipelines for Data Science and Machine Learning Applications.
                      </p>
                      <p>Veteran of the Kentucky Air National Guard, served as a Crew Chief
                        on C-130’s. Combat tested Leadership skills — Veterans Advocate,
                        Hire Heroes USA Technology Mentor.
                      </p>
                      <p>Graduate of Southern New Hampshire University’s Information Technology
                        - Web Development program (B.S.) and Southern New Hampshire University’s
                        - Business program (A.S.).
                      </p>
                      <p>I enjoy solving real world problems with technology.</p>
                      <div class="home-buttons">
                        <a href="./img/Lucas_Coffey_Resume_2021.pdf" target="_blank" class="btn btn-primary">Download CV</a>
                        <nuxt-link target="_self" class="btn btn-secondary" to="/contact">Contact</nuxt-link>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <!-- Home Page Top Part -->
          <div id="content" class="page-content site-content single-post" role="main">
            <div class="row">
              <!--- Education start--->
              <div class=" col-xs-12 col-sm-6 ">
                <div class="block-title">
                  <h2>Education</h2>
                </div>
                <div id="timeline_1" class="timeline clearfix">
                  <div class="timeline-item clearfix">
                    <h5 class="item-period ">2016-2019</h5>
                    <span class="item-company">Southern New Hampshire University</span>
                    <h4 class="item-title">Information Technology - Web Development (B.S)</h4>
                    <p>Attended and completed Southern New Hampshire's Information Technology,
                      Bachelors degree program with a concentration in Web Development.
                    </p>
                  </div>
                  <div class="timeline-item clearfix">
                    <h5 class="item-period ">2015-2017</h5>
                    <span class="item-company">Southern New Hampshire University</span>
                    <h4 class="item-title">Business Administration - General (A.S.)</h4>
                    <p>Attended and completed Southern New Hampshire's Business Administration,
                      Associates degree program.
                    </p>
                  </div>
                  <div class="timeline-item clearfix">
                    <h5 class="item-period ">2001-2002</h5>
                    <span class="item-company">Community College of the Air Force</span>
                    <h4 class="item-title">Aerospace Maintenance - C-130H - Little Rock AFB</h4>
                    <p>Attended and completed the U.S. Air Force C-130 specific Aircraft Maintenance
                      Training program.
                    </p>
                  </div>
                  <div class="timeline-item clearfix">
                    <h5 class="item-period ">2001-2002</h5>
                    <span class="item-company">Community College of the Air Force</span>
                    <h4 class="item-title">Aerospace Maintenance - Cargo Aircraft - Sheppard AFB</h4>
                    <p>Attended and completed the U.S. Air Force General Cargo Aircraft Maintenance
                      Training program.
                    </p>
                  </div>
                  <div class="timeline-item clearfix">
                    <h5 class="item-period ">2001-2002</h5>
                    <span class="item-company">Community College of the Air Force</span>
                    <h4 class="item-title">Basic Military Training - Lackland AFB</h4>
                    <p>Attended and completed the U.S. Air Force Basic Military Training with
                      the 316th Training Squadron at Lackland AFB, San Antonio, Texas .
                    </p>
                  </div>
                </div>
              </div>
              <!--- Education end --->
              <!---Experience start--->
              <div class=" col-xs-12 col-sm-6 ">
                <div class="block-title">
                  <h2>Experience</h2>
                </div>
                <div id="timeline_2" class="timeline clearfix">
                  <div class="timeline-item clearfix">
                    <h5 class="item-period current">2021 - Current</h5>
                    <span class="item-company">Mentor & Volunteer</span>
                    <h4 class="item-title">Veterans Advocate</h4>
                    <p><strong><a href="https://www.linkedin.com/company/vetsclouds">Vets in the Clouds</a></strong> - Creator / Founder of
                      <a href="https://join.slack.com/t/vetsclouds/shared_invite/zt-qbrp5yld-YdZ4NWoOcLQzcEhxLUZ62A">Vets in the Clouds</a>,
                      an online community for transitioning military, veterans and military
                      service members to gather discuss and learn about a career in cloud
                      technologies. Our GitHub page is <a href="https://github.com/AWS-Military-Veterans-User-Group">Vets in the Clouds</a>.
                      This open source project is managed by me, but maintained by the community.
                    </p>
                    <p><strong>Hire Heroes USA</strong> - SME in Cloud Computing, Data Science,
                      and Machine Learning. Cloud Computing Mentor to Veterans, Active Duty
                      and Military Spouses to help progress their careers in the tech industry
                      through <a href="https://www.hireheroesusa.org/">Hire Heroes USA</a>.
                    </p>
                    <p><strong>The KEY</strong> - SME in Cloud Computing, Data Science,
                      and Machine Learning. Cloud Computing Mentor to Veterans, Active Duty
                      and Military Spouses to help progress their careers in the tech industry
                      through <a href="https://www.linkedin.com/company/thekeyteamdomingo/">The KEY</a>.
                    </p>
                  </div>
                  <div class="timeline-item clearfix">
                    <h5 class="item-period ">2020 - Current</h5>
                    <span class="item-company"></span>
                    <h4 class="item-title">Cloud-Native Data Architect and Data Engineer</h4>
                    <p>After several years of working on various projects as a Full Stack software
                      engineer, it became evident that data was the next frontier. After passing
                      the AWS Solutions architect exam I decided that it was time to focus on
                      the field of Data Science from a Cloud-Native perspective. While I find
                      Data Science interesting my background as an AWS Solutions Architect and
                      Python Developer prepared well to manage the flow and migration of data,
                      leaving me little choice but to pursue roles as a Data Architect / Data Engineer.
                    </p>
                  </div>
                  <div class="timeline-item clearfix">
                    <h5 class="item-period ">2015 - 2021</h5>
                    <span class="item-company">Open Source Projects</span>
                    <h4 class="item-title">Software Engineer</h4>
                    <p>Contributor, Maintainer and Developer on a variety of Open-Source projects,
                      including Buffalo, Beatrio and Vets in the Clouds.
                    </p>
                  </div>
                  <div class="timeline-item clearfix">
                    <h5 class="item-period ">2001 - 2006</h5>
                    <span class="item-company">Kentucky Air National Guard</span>
                    <h4 class="item-title">Crew Chief - C-130H</h4>
                    <p>U.S. Military experience: C-130 Crew Chief</p>
                    <p>Job consisted of Maintain aircraft, support equipment (SE), and forms and
                      records. Perform production supervisor, flight chief, expediter, crew chief,
                      support, aero repair, and maintenance functions.
                    </p>
                    <p>Advise on problems maintaining, servicing, and inspecting aircraft and
                      aerospace SE. Use technical data to diagnose and solve maintenance problems
                      on aircraft systems. Interpret and advise on maintenance procedures and
                      policies to repair aircraft and SE.
                    </p>
                    <p>Supervise and assist in launching and recovering aircraft. Review maintenance
                      data collection summaries to determine trends and production effectiveness.
                      Perform crash recovery duties.
                    </p>
                    <p>Perform staff and supervisory management functions using data driven
                      decision making.
                    </p>
                  </div>
                </div>
              </div>
              <!---Experience end--->
            </div>
						<!---Certifications--->
						<div class="row">
							<div class=" col-xs-12 col-sm-12 ">
								<div class="p-20"></div>
								<div class="block-title">
									<h2>Certificates</h2>
								</div>
							</div>
						</div>
						<!--- Cert 1 - ITIL -->
						<div class="row">
							<div class=" col-xs-12 col-sm-6 ">
								<a href="/img/certs/my-certs/ITIL-4.png" class="lightbox">
									<div class="certificate-item clearfix">
										<div class="certi-logo">
											<img src="/img/certs/ITIL.png" alt="logo">
										</div>
										<div class="certi-content">
											<div class="certi-title">
												<h4>ITIL V4</h4>
											</div>
											<div class="certi-id">
												<span>Membership ID: XXXX</span>
											</div>
											<div class="certi-date">
												<span>19 April 2018</span>
											</div>
											<div class="certi-company">
												<span></span>
											</div>
										</div>
									</div>
								</a>
							</div>
							<!--- Cert 2 - Cloud Practitioner -->
							<div class=" col-xs-12 col-sm-6 ">
								<a href="img/certs/my-certs/AWS-CP.png"
									class="lightbox">
									<div class="certificate-item clearfix">
										<div class="certi-logo">
											<img src="img/certs/AWS.jpg" alt="logo">
										</div>
										<div class="certi-content">
											<div class="certi-title">
												<h4>AWS Cloud Practitioner</h4>
											</div>
											<div class="certi-id">
												<span>Membership ID: XXXX</span>
											</div>
											<div class="certi-date">
												<span>19 April 2018</span>
											</div>
											<div class="certi-company">
												<span></span>
											</div>
										</div>
									</div>
								</a>
							</div>
							<!--- Cert 3 - Solutions Architect - Associate -->
							<div class=" col-xs-12 col-sm-6 ">
								<a href="#"
									class="lightbox">
									<div class="certificate-item clearfix">
										<div class="certi-logo">
											<img src="img/certs/AWS.jpg" alt="logo">
										</div>
										<div class="certi-content">
											<div class="certi-title">
												<h4>AWS Solutions Architect - Associate</h4>
											</div>
											<div class="certi-id">
												<span>Membership ID: XXXX</span>
											</div>
											<div class="certi-date">
												<span>19 April 2018</span>
											</div>
											<div class="certi-company">
												<span></span>
											</div>
										</div>
									</div>
								</a>
							</div>
							<!--- Next Section --->
							<div class="p-40"></div>
							<div class="p-40"></div>
						</div>
						<div class="row">
							<div class=" col-xs-12 col-sm-12 ">
								<div class="p-20"></div>
								<div class="block-title">
									<h2>Latest Blogs</h2>
								</div>
							</div>
						</div>
						<div class="row">
                <div class=" col-xs-12 col-sm-12 ">
                    <posts post-type="blog" :amount="3" />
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
    data() {
      return {
        settings: {
          arrows: false,
          dots: false,
          autoplay:true,
          autoplaySpeed	:3000
        },
      }
    },
  }
</script>