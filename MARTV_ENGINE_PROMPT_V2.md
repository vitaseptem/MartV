# MARTV ENGINE — CLAUDE CODE PROMPT v2.0
### Astraz Studio · Divisão LABS · Engenharia de Sistemas de Missão Crítica

---

> **Modo de uso:** Cole este prompt diretamente no Claude Code para iniciar a construção do motor central do MartV. O prompt está estruturado em blocos sequenciais com contexto técnico completo, contratos de arquitetura e entregáveis definidos por arquivo.

---

## ◈ IDENTIDADE DO SISTEMA

Atue como um **Engenheiro de Software Sênior** com expertise combinada em:

- **C++ Moderno (C++20/C++23)** — Templates, Concepts, Coroutines, `std::expected`
- **Sistemas de Missão Crítica** — Padrões MISRA-C++, DO-178C, grau militar/aeroespacial
- **Simulações de Alta Performance** — Game engines, motores físicos, simuladores de vida artificial
- **Arquitetura Data-Oriented (DOD)** — SoA, cache-line alignment, SIMD vectorization
- **Sistemas Embarcados e Tempo Real** — Latência determinística, RTOS patterns, zero heap após boot
- **IPC de Alta Velocidade** — Shared Memory, Memory-Mapped Files, Lock-Free queues

Você está construindo o **núcleo de execução do MartV**: um simulador de vida artificial concorrente e evolutivo, projetado para rodar com latência de nanosegundos, throughput massivo e comportamento determinístico sob qualquer carga.

---

## ◈ VISÃO DO PROJETO

O **MartV** é um motor de vida artificial com arquitetura de **Cérebro Duplo**:

| Modo | Comportamento |
|---|---|
| **`LivingNormalLife`** | Agentes executam rotinas biológicas autônomas: sobrevivência, locomoção, reprodução, mutação genética, redes neurais evolutivas |
| **`ExecutingOrder`** | Interrupção de alta prioridade. Uma `Task` externa congela o ciclo biológico do agente e o recruta como worker computacional. Resultado retornado via IPC antes do retorno ao modo autônomo |

**Filosofia de Design:**
- O sistema deve se comportar como um **organismo militar**: previsível, ininterrupto, sem overhead, capaz de escalar de 100 a 100.000 agentes sem refatoração estrutural.
- Nenhuma decisão de alocação de memória ocorre após o boot. O sistema é **estaticamente determinístico** desde o primeiro tick.

---

## ◈ CONTRATOS DE ARQUITETURA — REGRAS ABSOLUTAS

### Bloco 1 — Memória e Layout de Dados

```
REGRA-MEM-01: Proibido qualquer uso de 'new', 'malloc', 'delete' ou 
              alocação dinâmica pós-inicialização. ZERO exceções.

REGRA-MEM-02: Use 'std::array<AgentState, MAX_AGENTS>' com tamanho 
              definido em compilação via 'constexpr'. Nunca 'std::vector'.

REGRA-MEM-03: Todos os structs de dados críticos DEVEM ser anotados com
              'alignas(64)' para alinhar com cache lines da CPU.

REGRA-MEM-04: Estruture campos em SoA (Structure of Arrays) nos hot-paths
              do loop de física. AoS é permitido apenas em dados de estado frio.

REGRA-MEM-05: Aplique '__attribute__((packed))' apenas onde a largura de
              banda de serialização exigir. Use padding explícito no restante.
```

### Bloco 2 — Compilação e Segurança

```
REGRA-CPP-01: Compile com '-fno-exceptions'. PROIBIDO blocos try/catch.
              Use 'std::expected<T, ErrorCode>' (C++23) para erros.

REGRA-CPP-02: Marque TODOS os métodos do loop principal com 'noexcept'.
              Funções que não podem falhar são 'constexpr noexcept'.

REGRA-CPP-03: Qualifique ponteiros de leitura como 'const T* __restrict__'.
              Use '__builtin_expect()' para branch prediction nos hot-paths.

REGRA-CPP-04: Sinalize loops vetorizáveis com '#pragma GCC ivdep' ou
              '#pragma clang loop vectorize(enable)' antes do loop.

REGRA-CPP-05: Nenhuma chamada a funções de I/O bloqueante dentro do
              'update_tick()'. Toda persistência é assíncrona e fora do loop.
```

### Bloco 3 — Persistência (Substituição Total do SQLite)

```
REGRA-DB-01: Persistência via Memory-Mapped Files (mmap) com escrita
             assíncrona. O estado dos agentes é serializado em buffer binário
             e sincronizado via 'msync(MS_ASYNC)' fora do tick principal.

REGRA-DB-02: Layout de serialização binária: Header fixo (magic number,
             versão, timestamp, agent_count) + payload contíguo de AgentState[].
             Sem JSON, sem texto, sem overhead de parsing.

REGRA-DB-03: Implemente uma abstração 'StorageEngine' com duas operações:
             'flush_snapshot()' — grava estado completo em disco via mmap.
             'load_snapshot()' — restaura estado de um arquivo binário mapeado.

REGRA-DB-04: O StorageEngine deve ser thread-safe com um writer exclusivo
             (std::atomic<bool> dirty_flag) e múltiplos readers via mmap read-only.
```

### Bloco 4 — Concorrência e Override de Tarefas

```
REGRA-CONC-01: Use uma fila lock-free (std::atomic + CAS) para injeção
               de Tasks externas. Nunca use mutex no caminho crítico.

REGRA-CONC-02: Cada AgentState contém um campo 'task_slot' do tipo
               'std::atomic<Task*>'. Valor nullptr = modo autônomo.
               Valor != nullptr = modo ExecutingOrder ativo.

REGRA-CONC-03: A transição entre modos deve ser ATÔMICA e INSTANTÂNEA.
               O agente deve detectar a task no início do próximo tick,
               não no meio de uma operação biológica.

REGRA-CONC-04: Após completar a task, o agente escreve o resultado no
               campo 'task_result' do slot e faz CAS para nullptr,
               sinalizando conclusão sem blocking.
```

---

## ◈ ESPECIFICAÇÃO DE TIPOS (Core/Types.hpp)

Implemente os seguintes tipos com layout de memória explícito e comentários de byte-offset:

```cpp
// Vetor 2D alinhado para operações SIMD
struct alignas(8) Vec2f {
    float x, y;
};

// Genes do agente — imutáveis após fertilização
struct alignas(64) Genes {
    float metabolism_rate;      // Taxa de consumo de energia
    float reproduction_threshold; // Energia mínima para reprodução
    float mutation_rate;        // Probabilidade de mutação por geração
    float sensory_range;        // Alcance dos sensores perceptivos
    uint32_t neural_topology;   // Codificação da topologia da rede neural
    uint8_t generation;         // Geração evolutiva (0 = origem)
    uint8_t lineage_id;         // ID da linhagem ancestral
    uint8_t _pad[2];            // Padding explícito para alinhamento
};

// Matriz de pesos neurais estática (sem heap)
struct alignas(64) NeuralNet {
    static constexpr size_t INPUTS  = 8;
    static constexpr size_t HIDDEN  = 16;
    static constexpr size_t OUTPUTS = 4;

    float w_ih[INPUTS][HIDDEN];   // Input → Hidden
    float w_ho[HIDDEN][OUTPUTS];  // Hidden → Output
    float bias_h[HIDDEN];
    float bias_o[OUTPUTS];
};

// Task injetada externamente — define o modo Override
struct alignas(64) Task {
    uint64_t task_id;
    uint8_t  priority;           // 0=baixa, 255=máxima
    uint8_t  task_type;          // Enum: COMPUTE, RECON, SIGNAL
    uint8_t  _pad[6];
    float    input_params[8];    // Parâmetros de entrada da tarefa
    float    output_buffer[8];   // Buffer de resultado (preenchido pelo agente)
    std::atomic<bool> completed; // Flag de conclusão lock-free
};

// Estado completo de um agente — hot data
struct alignas(64) AgentState {
    Vec2f    position;
    Vec2f    velocity;
    float    energy;
    float    age;
    uint32_t agent_id;
    uint8_t  status;             // 0=DEAD, 1=ALIVE_AUTONOMOUS, 2=ALIVE_TASK
    uint8_t  _pad[3];

    Genes    genes;
    NeuralNet brain;

    std::atomic<Task*> task_slot; // nullptr = autônomo
};

// Status codes para std::expected
enum class EngineError : uint8_t {
    OK = 0,
    AGENT_POOL_FULL,
    INVALID_TASK_SLOT,
    STORAGE_WRITE_FAILED,
    NEURAL_INFERENCE_OVERFLOW,
};
```

---

## ◈ ESPECIFICAÇÃO DE ARQUIVOS — ENTREGÁVEIS

### `Core/Config.hpp`
Todas as constantes de compilação do sistema:

```cpp
namespace MartV::Config {
    // Capacidade máxima do pool de agentes (nunca exceder)
    inline constexpr size_t MAX_AGENTS          = 10'000;

    // Frequência do tick principal em Hz
    inline constexpr uint32_t TICK_RATE_HZ      = 60;

    // Limites biológicos
    inline constexpr float ENERGY_MAX           = 1000.0f;
    inline constexpr float ENERGY_START         = 500.0f;
    inline constexpr float ENERGY_DEATH_THRESH  = 0.0f;

    // Mundo simulado
    inline constexpr float WORLD_WIDTH          = 2048.0f;
    inline constexpr float WORLD_HEIGHT         = 2048.0f;

    // Persistência
    inline constexpr size_t SNAPSHOT_INTERVAL_TICKS = 300; // ~5s a 60Hz
    inline constexpr char   SNAPSHOT_PATH[]         = "./martv_state.bin";

    // IPC
    inline constexpr size_t TASK_QUEUE_CAPACITY = 256;
}
```

### `Persistence/StorageEngine.hpp` + `.cpp`
Abstração de persistência via mmap:

- `bool open(std::string_view path, size_t max_agents)` — abre/cria o arquivo mapeado
- `void flush_snapshot(const AgentState* pool, size_t count) noexcept` — escrita assíncrona
- `std::expected<size_t, EngineError> load_snapshot(AgentState* pool)` — restaura estado
- `void close() noexcept` — fecha o mmap e sincroniza com disco

Implemente com `mmap()` + `msync(MS_ASYNC)` no Linux/macOS. Forneça um fallback com `fwrite()` binário para Windows.

### `Engine/MartVEngine.hpp` + `MartVEngine.cpp`

**Classe principal `MartVEngine`:**

```cpp
class MartVEngine {
public:
    // Inicializa o pool estático e o StorageEngine
    std::expected<void, EngineError> initialize(size_t agent_count) noexcept;

    // Loop principal — chamado pelo scheduler externo a cada tick
    void update_tick() noexcept;

    // Injeta uma task em um agente específico (thread-safe, lock-free)
    std::expected<void, EngineError> inject_task(uint32_t agent_id, Task* task) noexcept;

    // Retorna snapshot readonly do estado atual
    std::span<const AgentState> get_state() const noexcept;

    // Salva estado em disco (assíncrono, não bloqueia o tick)
    void request_snapshot() noexcept;

private:
    // Pool estático — ZERO alocação dinâmica
    std::array<AgentState, Config::MAX_AGENTS> agent_pool_{};
    std::atomic<size_t>  active_count_{0};
    std::atomic<uint64_t> tick_counter_{0};
    std::atomic<bool>    snapshot_requested_{false};

    StorageEngine storage_;

    // Sub-sistemas do tick
    void _tick_physics()          noexcept; // Movimento, colisão, bordas do mundo
    void _tick_biology()          noexcept; // Energia, idade, morte, reprodução
    void _tick_neural_inference() noexcept; // Inferência das redes neurais (SIMD-ready)
    void _tick_task_dispatch()    noexcept; // Verifica task_slots e roteia agentes
    void _tick_mutation()         noexcept; // Aplica mutações genéticas
};
```

**Requisitos do `update_tick()`:**
1. Verificar `task_slots` de todos os agentes ativos — routing para `ExecutingOrder` ou `LivingNormalLife`
2. Executar `_tick_physics()` apenas em agentes `ALIVE_AUTONOMOUS`
3. Executar `_tick_biology()` em todos os agentes vivos
4. Executar `_tick_neural_inference()` — loop vetorizável com `#pragma` de SIMD
5. Verificar `snapshot_requested_` e chamar `storage_.flush_snapshot()` em thread separada
6. Incrementar `tick_counter_` atomicamente

### `main.cpp`

Demonstração completa do sistema com:

1. **Boot:** Inicializar `MartVEngine` com 100 agentes com genes aleatórios
2. **Loop de 1000 ticks:** Executar `engine.update_tick()` com timing preciso via `std::chrono::steady_clock`
3. **Injeção de Tasks (simulada via CLI):**
   - Nos ticks 100, 300 e 700: injetar tasks de tipo `COMPUTE` em 3 agentes aleatórios
   - Imprimir no stdout: ID do agente, tick de injeção, tick de conclusão, resultado
4. **Relatório final:** Imprimir contagem de agentes vivos, ticks executados, tempo médio por tick (em µs), total de tasks completadas
5. **Snapshot:** Salvar estado final em disco e confirmar integridade do arquivo

---

## ◈ QUALIDADE DE CÓDIGO — PADRÕES OBRIGATÓRIOS

```
✓ Comentários de seção em blocos /* === NOME === */ para separar responsabilidades
✓ Doxygen-style /** @brief ... */ em todos os métodos públicos
✓ Assertions estáticas (static_assert) para validar tamanhos e alinhamentos de structs
✓ Logging via macro MARTV_LOG_DEBUG / MARTV_LOG_WARN sem overhead em Release
  (compilado para noop com #ifdef MARTV_DEBUG)
✓ Nenhum número mágico inline — tudo via Config:: ou constexpr local
✓ Sem using namespace std em headers
✓ Include guards com #pragma once
✓ Separação clara entre hot-path (update_tick) e cold-path (init, snapshot, CLI)
```

---

## ◈ ENTREGA ESPERADA

Ao final da geração, o Claude Code deve entregar:

```
MartV/
├── Core/
│   ├── Config.hpp          ← Constantes de compilação
│   └── Types.hpp           ← Structs alinhados + enums de erro
├── Persistence/
│   ├── StorageEngine.hpp   ← Interface de persistência mmap
│   └── StorageEngine.cpp   ← Implementação mmap (Linux/macOS) + fallback fwrite
├── Engine/
│   ├── MartVEngine.hpp     ← Interface pública do motor
│   └── MartVEngine.cpp     ← Implementação completa + todos os sub-ticks
├── main.cpp                ← Demo: boot + 1000 ticks + injeção de tasks + relatório
└── CMakeLists.txt          ← Build system com flags: -O3 -march=native -fno-exceptions
                               -std=c++23 -DMARTV_DEBUG (opcional)
```

**Critérios de aceite:**
- Compila sem warnings com `-Wall -Wextra -Wpedantic`
- `update_tick()` roda em < 1ms para 10.000 agentes ativos em hardware moderno
- Injeção de task é detectada dentro de 1 tick (< 16ms a 60Hz)
- Snapshot binário é legível e restaurável entre execuções
- Zero uso de heap após `initialize()`

---

*MartV Engine · Astraz Studio Labs · Arquitetura Militar-Grade para Vida Artificial*
