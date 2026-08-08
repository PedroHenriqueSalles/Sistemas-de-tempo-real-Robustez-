# Sistemas-de-tempo-real-Robustez-

Projeto com ESP32 (desenvolvido na plataforma wokwi) focado em sistemas em tempo real, concorrência e tolerância a falhas utilizando o FreeRTOS. A aplicação simula um fluxo de processamento de dados monitorado em tempo real, onde tarefas independentes gerenciam desde a coleta de dados até o tratamento automático de erros e alertas de sistema.

Para tornar o projeto mais dinâmico, incluí um botão físico para injetar falhas propositais e testar a resiliência do código. Com o uso de Queues, Mutex e Semáforos, o sistema consegue identificar a interrupção no fluxo, limpar buffers travados e disparar alarmes visuais via LED, garantindo uma recuperação limpa e segura!

<img width="586" height="473" alt="image" src="https://github.com/user-attachments/assets/2784555f-43fd-4d0c-afa9-683fe57df23b" />
