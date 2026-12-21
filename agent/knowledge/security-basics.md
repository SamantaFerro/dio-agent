# Fundamentos de Cibersegurança — GuardAI

## 1. Conceitos Fundamentais
* **Vulnerabilidade:** Fraqueza ou falha em um sistema, código, configuração ou processo que pode ser explorada.
* **Ameaça:** Qualquer agente, evento ou circunstância com potencial para explorar uma vulnerabilidade e causar dano.
* **Risco:** Probabilidade de uma ameaça explorar uma vulnerabilidade multiplicada pelo impacto que isso causaria ao negócio ou sistema.

## 2. Tríade CID (Pilares da Segurança da Informação)
* **Confidencialidade:** Garantir que a informação seja acessada apenas por pessoas ou sistemas autorizados.
* **Integridade:** Garantir que os dados não sejam alterados ou destruídos de forma não autorizada.
* **Disponibilidade:** Garantir que sistemas e dados estejam acessíveis sempre que usuários autorizados precisarem.

## 3. Princípios Defensivos Essenciais
* **Princípio do Menor Privilégio:** Conceder apenas as permissões mínimas necessárias para executar uma tarefa.
* **Validação e Sanitização de Entradas:** Nunca confiar em dados fornecidos pelo usuário; usar consultas parametrizadas (*Prepared Statements*) e validação estrita.
* **Defesa em Profundidade:** Aplicar múltiplas camadas de controle (rede, aplicação, autenticação, monitoramento), sem depender de uma única barreira.
* **Superfície de Ataque Mínima:** Desativar portas, serviços e permissões desnecessárias antes de expor qualquer ambiente.
