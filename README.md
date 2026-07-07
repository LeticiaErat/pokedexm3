# Pokédex Multiplatform 🎮

Trabalho M1, M2 e M3 — Disciplina: Programação para Dispositivos Móveis II  
Professor: Welington Gadelha  
Universidade do Vale do Itajaí — UNIVALI

## Integrantes
- [Aline Borges]
- [Aline Laura]
- [Leticia Erat]

## Sobre o Projeto

Aplicação Pokédex desenvolvida com **Kotlin Multiplatform (KMP)** e **Compose Multiplatform**, suportando Android e iOS a partir de uma base de código compartilhada.

## Funcionalidades

- **Home Screen** — Tela de entrada com visual impactante e botões de acesso rápido
- **Pokédex List** — Grade de Pokémons com busca em tempo real (Material3 SearchBar + LazyVerticalGrid)
- **Pokémon Details** — Detalhes completos com stats (LinearProgressIndicator), tipos com gradiente e botão "Adicionar ao Time"
- **Team Builder** — Tela para gerenciar o time (diferente por plataforma via `expect/actual`)
- Adição do GPS
- Adiação de Câmera para capturar o pokemon


## Tecnologias

- Kotlin Multiplatform 2.0.21
- Compose Multiplatform 1.7.0
- Jetpack Navigation (rotas tipadas com `@Serializable`)
- Material Design 3
- ViewModel + StateFlow (gerenciamento de estado)
- Mecanismo `expect/actual` para diferenciação de plataformas
