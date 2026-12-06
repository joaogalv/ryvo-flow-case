# RYVO Flow — um lugar para o próximo passo

RYVO Flow organiza tarefas com foco no celular: uma tarefa por vez, o resto espera. Está em **beta**, com APK, PWA e funcionamento offline.

![RYVO Flow — tarefa em foco no desktop e no celular](assets/task-case-task-1-1.jpg)

## O desafio

Listas de tarefas longas paralisam. A proposta é mostrar só o que importa agora e deixar concluir, adiar ou abrir a tarefa com um toque.

## O que eu fiz

- **Interface** — fluxo de fila, tarefa em foco e conclusão
- **Um só código** — React Native com Expo, para Android e web
- **Dados** — sincronização pelo Supabase, com fila offline
- **Voz** — criação de tarefas falando

```mermaid
flowchart LR
  A[Android] --> C[Código único<br/>React Native + Expo]
  W[Web / PWA] --> C
  C --> F[Fila offline]
  F --> S[(Supabase)]
```

![RYVO Flow — outras telas](assets/task-case-task-2-2.jpg)

## Estado

Beta. O próximo ciclo aguarda o retorno dos testadores. **React Native · Mobile · PWA**

---

O código do RYVO Flow é privado. Este repositório é só o estudo de caso.
Mais projetos e contato em **[joaogalvi.tech](https://joaogalvi.tech)**.

<sub>As telas usam tarefas fictícias.</sub>
