# 📱 JP Mídia Indoor — Player Android TV

App responsável por **exibir** as mídias gerenciadas no [Dashboard JP Mídia Indoor](https://github.com/WamanaDev/JP-Midia-Indoor), transformando dispositivos Android em telas de **Digital Signage**.

> Parte do mesmo projeto autoral: um sistema Full Stack de gerenciamento de mídia digital que idealizei e desenvolvi sozinho, do zero ao deploy em produção.

---

## 🎯 Papel no sistema

```
Dashboard Web (admin cadastra/atualiza mídia)
        │
        ▼
  API + Supabase Realtime
        │
        ▼
  Player Android TV  ← este repositório
        │
        ▼
  TV / Monitor / Android Box
```

O Player escuta mudanças em tempo real (via Supabase Realtime) e atualiza a playlist automaticamente — sem precisar reiniciar ou dar refresh manual no dispositivo.

---

## ✨ Funcionalidades

- 📺 Reprodução de imagens, vídeos e PDFs em tela cheia
- 🔄 Sincronização automática com o dashboard via Supabase Realtime (`playlist_items` e `screens`)
- 🔗 Pareamento da TV por código de 6 caracteres
- 🕒 Overlays e telas cheias de hora, clima e notícias (RSS), com catálogo de estilos e 46 templates
- 🚨 Alerta de emergência em tela cheia, por cima de qualquer conteúdo
- 🌐 Download e cache local dos conteúdos, reprodução contínua da playlist

---

## 🛠️ Tecnologias

- **Expo / React Native** (TypeScript), com build Android via `expo-dev-client`
- **Supabase JS** (Realtime e leitura das playlists)
- expo-av / react-native-video, react-native-pdf, expo-file-system
- Legend State (estado), expo-secure-store (token da tela)
- three.js / expo-gl (templates animados)

---

## 🚀 Como executar

### Pré-requisitos
```
Node.js 20+
Android Studio com emulador Android TV, ou um dispositivo Android
```

### Passos
```bash
git clone https://github.com/WamanaDev/Midia-Indoor-APP.git
cd Midia-Indoor-APP
npm install
cp .env.example .env   # EXPO_PUBLIC_SUPABASE_URL e EXPO_PUBLIC_SUPABASE_ANON_KEY
npm run android
```

---

## 🎯 Casos de uso

Lojas · Restaurantes · Clínicas · Academias · Farmácias · Recepções · Totens de atendimento · Painéis informativos

---

## 🌐 Projeto relacionado

| Link | Descrição |
| --- | --- |
| 💻 [Dashboard (repositório)](https://github.com/WamanaDev/JP-Midia-Indoor) | Painel administrativo que alimenta este player |
| 🌐 [Demo do Dashboard](https://jpdash20.vercel.app/) | Ambiente em produção |

---

## 👨‍💻 Autor

**Wictor Pamplona** — Desenvolvedor Full Stack Júnior (Node.js/React)

- GitHub: [github.com/WamanaDev](https://github.com/WamanaDev)
- LinkedIn: [linkedin.com/in/wictor-pamplona](https://www.linkedin.com/in/wictor-pamplona)
- E-mail: wictorpamp@gmail.com
- 
