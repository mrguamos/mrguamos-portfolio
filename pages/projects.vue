<template>
  <div class="mx-auto mb-16 flex w-full max-w-6xl flex-col px-6">
    <section class="pt-16 pb-6">
      <span
        v-reveal
        class="font-mono text-xs uppercase tracking-[0.4em] text-cyan-400"
        >&gt; loading modules_</span
      >
      <h1 v-reveal="100" class="mt-4 text-5xl font-bold text-white md:text-6xl">
        <span class="gradient-text">//</span> Projects
      </h1>
      <p v-reveal="200" class="mt-4 max-w-xl font-light text-slate-400">
        Things I've built: Mac utilities I release for free, and side projects
        across blockchain, edge runtimes, CI pipelines, and frontend frameworks.
      </p>
    </section>

    <section class="grid grid-cols-1 gap-6 md:grid-cols-2 xl:grid-cols-3">
      <div
        v-for="(project, index) in projects"
        :key="project.url"
        v-reveal="(index % 3) * 120"
      >
        <ProjectCards
          :title="project.title"
          :url="project.url"
          :icon="project.icon"
          :image="project.image"
          class="h-full"
          >{{ project.content }}</ProjectCards
        >
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
type Project = {
  title: string
  url: string
  icon?: string
  image?: string
  content: string
}

const projects: Project[] = [
  {
    title: 'Cella',
    url: 'https://github.com/mrguamos/cella',
    image: 'cella-icon.png',
    content:
      'Notch app for macOS: music with synced lyrics, calendar, file tray, clipboard, timers and Claude Code approvals in the MacBook notch. Built with Rust and GPUI.',
  },
  {
    title: 'Porta',
    url: 'https://github.com/mrguamos/porta',
    image: 'porta-icon.png',
    content:
      'SSH tunnel manager for the macOS menu bar: local, remote and SOCKS forwards with on/off switches, Keychain passwords and auto-reconnect. Built with Rust and GPUI.',
  },
  {
    title: 'Tessera',
    url: 'https://github.com/mrguamos/tessera',
    image: 'tessera-icon.png',
    content:
      'Window snapper for the macOS menu bar: halves, quarters and thirds with shortcuts, the menu or by dragging to a screen edge. Built with Rust and GPUI.',
  },
  {
    title: 'Spatia',
    url: 'https://github.com/mrguamos/spatia',
    image: 'spatia-icon.png',
    content:
      'Disk space visualizer for macOS: scans a disk into a ring chart you can click through, then moves what you pick to the Trash in one go. Built with Rust and GPUI.',
  },
  {
    title: 'Vigila',
    url: 'https://github.com/mrguamos/vigila',
    image: 'vigila-icon.png',
    content:
      'System monitor for the macOS menu bar: CPU, GPU, memory, disk, network, temperature and battery, with history graphs and top processes. Built with Rust and GPUI.',
  },
  {
    title: 'Copia',
    url: 'https://github.com/mrguamos/copia',
    image: 'copia-icon.png',
    content:
      'Clipboard history for the macOS menu bar, locked behind Touch ID and encrypted on disk. Built with Rust and GPUI.',
  },
  {
    title: 'Volara',
    url: 'https://github.com/mrguamos/volara',
    image: 'volara-icon.png',
    content:
      'Per-app volume mixer for the macOS menu bar, built with Rust, GPUI and Core Audio process taps.',
  },
  {
    title: 'DefiKnight',
    url: 'https://defiknight.mrqg.dev/',
    icon: 'skill-icons:solidity',
    content: 'Play To Earn Fantasy Medieval Blockchain NFT GAME',
  },
  {
    title: 'TikTok Downloader',
    url: 'https://kotkit.mrqg.dev/',
    icon: 'logos:tiktok-icon',
    content: 'TikTok Downloader made with NextJS',
  },
  {
    title: 'M3 Jenkinsfile',
    url: 'https://github.com/mrguamos/jenkins-pipeline-maven-multi-module',
    icon: 'vscode-icons:file-type-jenkins',
    content:
      'Cross Platform Jenkins Multi Branch Pipeline for Maven Multi-Module Project',
  },
  {
    title: 'Nebula',
    url: 'https://nebula.mrqg.dev/',
    icon: 'cib:the-movie-database',
    content:
      'Movie app demo built using NextJS, React, TailwindCSS, The Movie Database API and TypeScript.',
  },
  {
    title: 'PokeNext',
    url: 'https://pokenext.mrqg.dev/',
    icon: 'arcticons:pokemon-unite',
    content: 'Pokemon Gallery powered by PokéAPI',
  },
  {
    title: 'Online Portfolio',
    url: 'https://resume.mrqg.dev/',
    icon: 'bytesize:portfolio',
    content: 'My Personal Website',
  },
]
</script>
