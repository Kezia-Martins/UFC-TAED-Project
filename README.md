# UFC-TAED-Project
# Simon Says em FPGA — Divisão de Tarefas e Estrutura

## Divisão de Responsabilidades

| Categoria | Kézia | Wescley |
| :--- | :--- | :--- |
| **Lógica** | • FSM principal<br>• Comparador de jogadas<br>• Vitória / derrota<br>• Progressão de níveis | • Memória da sequência<br>• Controle de índice do playback<br>• Lógica de reprodução da sequência<br>• LFSR |
| **Periféricos** | • Controlador PS/2<br>• Debounce / filtro<br>• Decodificação das 4 teclas | • Sincronismo VGA<br>• Renderização dos 4 quadrantes<br>• Destaque de quadrante<br>• Controlador SPI<br>• Painel de informações SPI |
| **Temporização** | • Tempo limite de resposta<br>• Divisor de clock do jogo<br>• Temporização de nível | • Temporização do playback<br>• Pulsos de apresentação / destaque |

---