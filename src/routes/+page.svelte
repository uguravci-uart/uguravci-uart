<script lang="ts">
  import { Github, Linkedin, Twitter, Mail, ExternalLink, Code2, Terminal, Cpu } from 'lucide-svelte';

  const user = {
    name: "Ahmet Yılmaz",
    handle: "@ahmetyilmaz_dev",
    role: "Full Stack Developer",
    bio: "Modern web teknolojileri ve ölçeklenebilir sistemler üzerine çalışan tutkulu bir yazılım geliştiricisi. Açık kaynak aşığı.",
    location: "İstanbul, Türkiye",
    avatar: "https://api.dicebear.com/7.x/avataaars/svg?seed=Felix", // Placeholder avatar
    socials: [
      { name: "GitHub", icon: Github, url: "https://github.com", color: "hover:text-white" },
      { name: "LinkedIn", icon: Linkedin, url: "https://linkedin.com", color: "hover:text-blue-400" },
      { name: "Twitter", icon: Twitter, url: "https://twitter.com", color: "hover:text-blue-300" },
      { name: "Email", icon: Mail, url: "mailto:hello@example.com", color: "hover:text-red-400" }
    ]
  };

  const skills = [
    "JavaScript", "TypeScript", "React", "SvelteKit", "Node.js", "Go", "Docker", "PostgreSQL", "Tailwind CSS", "Git"
  ];

  const projects = [
    {
      title: "E-Ticaret Paneli",
      description: "Modern bir e-ticaret yönetim paneli. Satış istatistikleri, ürün yönetimi ve sipariş takibi.",
      tech: ["SvelteKit", "Tailwind", "Supabase"],
      url: "#"
    },
    {
      title: "TaskFlow",
      description: "Takımlar için gerçek zamanlı proje yönetim aracı. Kanban tahtası ve anlık bildirimler.",
      tech: ["React", "Firebase", "Redux"],
      url: "#"
    },
    {
      title: "DevPortfolio",
      description: "Yazılımcılar için minimalist ve hızlı portfolyo şablonu.",
      tech: ["Astro", "Tailwind"],
      url: "#"
    }
  ];
</script>

<div class="min-h-screen bg-background text-foreground flex flex-col items-center py-12 px-4 sm:px-6 lg:px-8">
  
  <!-- Profile Section -->
  <div class="max-w-3xl w-full space-y-8">
    <div class="flex flex-col items-center text-center space-y-4">
      <div class="relative w-32 h-32 rounded-full overflow-hidden border-4 border-muted shadow-xl">
        <img src={user.avatar} alt={user.name} class="w-full h-full object-cover" />
      </div>
      
      <div>
        <h1 class="text-3xl font-bold tracking-tight sm:text-4xl">{user.name}</h1>
        <p class="text-lg text-muted-foreground font-medium">{user.handle}</p>
        <div class="mt-2 inline-flex items-center px-3 py-1 rounded-full bg-secondary text-secondary-foreground text-sm font-medium">
          <Terminal class="w-4 h-4 mr-2" />
          {user.role}
        </div>
      </div>

      <p class="max-w-lg text-muted-foreground leading-relaxed">
        {user.bio}
      </p>

      <!-- Social Links -->
      <div class="flex space-x-4 mt-4">
        {#each user.socials as social}
          <a href={social.url} target="_blank" rel="noopener noreferrer" 
             class="p-2 rounded-full bg-secondary text-secondary-foreground transition-colors duration-200 {social.color} hover:bg-secondary/80">
            <svelte:component this={social.icon} class="w-5 h-5" />
            <span class="sr-only">{social.name}</span>
          </a>
        {/each}
      </div>
    </div>

    <!-- Skills Section -->
    <div class="mt-12">
      <h2 class="text-xl font-semibold mb-4 flex items-center">
        <Code2 class="w-5 h-5 mr-2 text-primary" />
        Yetenekler
      </h2>
      <div class="flex flex-wrap gap-2">
        {#each skills as skill}
          <span class="px-3 py-1 rounded-md bg-muted text-muted-foreground text-sm font-medium hover:bg-primary/10 hover:text-primary transition-colors cursor-default">
            {skill}
          </span>
        {/each}
      </div>
    </div>

    <!-- Projects Section -->
    <div class="mt-12">
      <h2 class="text-xl font-semibold mb-4 flex items-center">
        <Cpu class="w-5 h-5 mr-2 text-primary" />
        Projeler
      </h2>
      <div class="grid gap-6 sm:grid-cols-2">
        {#each projects as project}
          <a href={project.url} class="group block p-6 bg-card rounded-xl border border-border hover:border-primary/50 transition-all hover:shadow-lg hover:-translate-y-1">
            <div class="flex justify-between items-start mb-2">
              <h3 class="font-semibold group-hover:text-primary transition-colors">{project.title}</h3>
              <ExternalLink class="w-4 h-4 text-muted-foreground group-hover:text-primary" />
            </div>
            <p class="text-sm text-muted-foreground mb-4 line-clamp-2">{project.description}</p>
            <div class="flex flex-wrap gap-2">
              {#each project.tech as t}
                <span class="text-xs px-2 py-0.5 rounded-full bg-secondary text-secondary-foreground">
                  {t}
                </span>
              {/each}
            </div>
          </a>
        {/each}
      </div>
    </div>

    <!-- Contact CTA -->
    <div class="mt-16 text-center border-t border-border pt-8">
      <h2 class="text-2xl font-bold mb-2">Birlikte Çalışalım</h2>
      <p class="text-muted-foreground mb-6">Yeni projeler ve işbirlikleri için her zaman açığım.</p>
      <a href="mailto:hello@example.com" class="inline-flex items-center justify-center px-6 py-3 border border-transparent text-base font-medium rounded-md text-primary-foreground bg-primary hover:bg-primary/90 transition-colors shadow-lg shadow-primary/20">
        <Mail class="w-5 h-5 mr-2" />
        İletişime Geç
      </a>
    </div>

    <footer class="mt-16 text-center text-sm text-muted-foreground pb-8">
      <p>&copy; {new Date().getFullYear()} {user.name}. SvelteKit & Tailwind ile geliştirildi.</p>
    </footer>

  </div>
</div>