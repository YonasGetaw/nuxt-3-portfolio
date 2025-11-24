<template>
  <div class="pt-20">
    <!-- Hero Section -->
    <section class="py-20 bg-gradient-to-br from-blue-50 to-indigo-100 dark:from-slate-900 dark:to-slate-800">
      <div class="container mx-auto px-6">
        <div class="text-center max-w-3xl mx-auto animate-fade-in">
          <h1 class="text-5xl md:text-6xl font-bold text-slate-800 dark:text-white mb-6">
            About <span class="gradient-text">Me</span>
          </h1>
          <p class="text-xl text-slate-600 dark:text-slate-400 leading-relaxed">
            Passionate developer crafting digital experiences that make a difference. 
            Learn more about my journey, skills, and what drives me.
          </p>
        </div>
      </div>
    </section>

    <!-- Story Section -->
    <section class="py-20 bg-white dark:bg-slate-900">
      <div class="container mx-auto px-6">
        <div class="grid lg:grid-cols-2 gap-16 items-center">
          <!-- Image -->
          <div class="relative animate-slide-up">
            <div class="relative w-full max-w-md mx-auto">
              <!-- Background decoration -->
              <div class="absolute -inset-4 bg-gradient-to-r from-blue-400 to-purple-500 rounded-2xl blur-xl opacity-20"></div>
              
              <!-- Main image -->
              <div class="relative rounded-2xl overflow-hidden shadow-2xl hover-lift">
                <img 
                  src="/profile-placeholder.jpg" 
                  alt="John Doe working"
                  class="w-full h-96 object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/50 to-transparent"></div>
                
                <!-- Floating badge -->
                <div class="absolute bottom-6 left-6 bg-white/90 dark:bg-slate-800/90 backdrop-blur-sm rounded-full px-4 py-2">
                  <div class="flex items-center space-x-2">
                    <div class="w-3 h-3 bg-green-500 rounded-full animate-pulse"></div>
                    <span class="text-sm font-semibold text-slate-800 dark:text-white">Available for work</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Content -->
          <div class="space-y-6 animate-slide-up" style="animation-delay: 0.2s;">
            <h2 class="text-4xl font-bold text-slate-800 dark:text-white">My Story</h2>
            
            <div class="space-y-4 text-slate-600 dark:text-slate-400 leading-relaxed">
              <p>
                Hello! I'm John Doe, a passionate full-stack developer with over 5 years of experience 
                creating digital solutions that make a real impact. My journey started with a curiosity 
                about how websites work, and it has evolved into a career dedicated to crafting 
                exceptional user experiences.
              </p>
              
              <p>
                I believe in the power of clean code, thoughtful design, and continuous learning. 
                Every project is an opportunity to solve problems creatively and push the boundaries 
                of what's possible on the web.
              </p>

              <p>
                When I'm not coding, you'll find me exploring new technologies, contributing to 
                open-source projects, or sharing knowledge with the developer community.
              </p>
            </div>

            <!-- Personal Info -->
            <div class="grid sm:grid-cols-2 gap-6 pt-6">
              <div v-for="info in personalInfo" :key="info.label" class="flex items-center space-x-3 p-4 rounded-lg bg-slate-50 dark:bg-slate-800 hover-lift">
                <div class="w-10 h-10 bg-blue-100 dark:bg-blue-900/30 rounded-lg flex items-center justify-center flex-shrink-0">
                  <span class="text-blue-600 dark:text-blue-400 text-lg">{{ info.icon }}</span>
                </div>
                <div>
                  <div class="font-semibold text-slate-800 dark:text-white">{{ info.label }}</div>
                  <div class="text-sm text-slate-600 dark:text-slate-400">{{ info.value }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Values Section -->
    <section class="py-20 bg-slate-50 dark:bg-slate-800">
      <div class="container mx-auto px-6">
        <div class="text-center mb-16 animate-fade-in">
          <h2 class="text-4xl font-bold text-slate-800 dark:text-white mb-4">My Values</h2>
          <p class="text-xl text-slate-600 dark:text-slate-400 max-w-2xl mx-auto">
            The principles that guide my work and approach to every project
          </p>
        </div>

        <div class="grid md:grid-cols-3 gap-8">
          <div 
            v-for="(value, index) in values" 
            :key="value.title"
            class="bg-white dark:bg-slate-900 rounded-2xl p-8 text-center hover-lift animate-scale-up"
            :style="`animation-delay: ${index * 0.1}s`"
          >
            <div class="w-16 h-16 bg-blue-100 dark:bg-blue-900/30 rounded-2xl flex items-center justify-center mx-auto mb-6">
              <span class="text-2xl">{{ value.icon }}</span>
            </div>
            <h3 class="text-xl font-bold text-slate-800 dark:text-white mb-4">{{ value.title }}</h3>
            <p class="text-slate-600 dark:text-slate-400 leading-relaxed">{{ value.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Call to Action -->
    <section class="py-20 bg-gradient-to-r from-blue-600 to-purple-600 text-white">
      <div class="container mx-auto px-6 text-center">
        <div class="max-w-3xl mx-auto animate-fade-in">
          <h2 class="text-4xl font-bold mb-6">Let's Work Together</h2>
          <p class="text-xl mb-8 opacity-90">
            Ready to bring your next project to life? I'd love to hear about your ideas and how we can collaborate.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <a href="/contact" class="bg-white text-blue-600 px-8 py-4 rounded-xl font-semibold hover:scale-105 transition-transform duration-300 shadow-lg">
              Start a Project
            </a>
            <a href="#contact" class="border-2 border-white text-white px-8 py-4 rounded-xl font-semibold hover:bg-white hover:text-blue-600 transition-all duration-300">
              Get In Touch
            </a>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
useSeoMeta({
  title: 'About - John Doe',
  description: 'Learn more about John Doe, a passionate full-stack developer with over 5 years of experience creating digital solutions.'
})

const personalInfo = [
  { label: 'Location', value: 'New York, NY', icon: '📍' },
  { label: 'Experience', value: '5+ Years', icon: '💼' },
  { label: 'Education', value: 'Computer Science', icon: '🎓' },
  { label: 'Availability', value: 'Open to Opportunities', icon: '✅' }
]

const values = [
  {
    icon: '🎯',
    title: 'Quality First',
    description: 'I never compromise on quality. Every line of code and every pixel matters in delivering exceptional results.'
  },
  {
    icon: '🚀',
    title: 'Innovation',
    description: 'I stay updated with the latest technologies and trends to bring innovative solutions to every project.'
  },
  {
    icon: '🤝',
    title: 'Collaboration',
    description: 'I believe the best results come from working closely with clients and understanding their vision.'
  }
]
</script>

<style scoped>
.gradient-text {
  background: linear-gradient(135deg, #3b82f6, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
</style>