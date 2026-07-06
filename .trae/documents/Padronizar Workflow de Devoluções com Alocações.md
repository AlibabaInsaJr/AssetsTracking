Vou otimizar o fluxo do componente de **Devoluções** para seguir o mesmo padrão eficiente e robusto do componente de **Alocações**, garantindo que todos os dados do equipamento sejam visualizados corretamente.

### Análise do Problema
O componente de detalhes de alocação (`detalhes-alocacao`) carrega os itens de forma eficiente e busca os detalhes completos (Marca, Modelo, Tipo) de cada equipamento. Já o componente de devolução (`detalhes-devolucao`) atual faz uma "ginástica" desnecessária: ele baixa *todas* as alocações do sistema para tentar descobrir qual equipamento foi devolvido, o que é lento e propenso a falhas (exibindo traços "—" quando não consegue cruzar os dados).

### Plano de Implementação

#### 1. Backend (Java/Spring)
Vou ajustar o `ItemsDevolucaoMapper` para enviar diretamente o ID do equipamento no DTO. A entidade `ItemsDevolucao` já possui a relação com o equipamento, mas o mapeador não estava expondo essa informação para o frontend.
- **Arquivo**: `ItemsDevolucaoMapper.java`
- **Ação**: Adicionar mapeamento `@Mapping(source = "equipamento.id", target = "equipamentoId")`.

#### 2. Frontend (Angular)
Vou refatorar o `DetalhesDevolucaoComponent` para eliminar a dependência de carregar todas as alocações e usar o ID direto que o backend passará a fornecer.

- **Otimização de Busca**: Substituir `listar()` (que traz tudo) por `listarPorDevolucao(id)` no serviço `ItemsDevolucaoService`, que já existe mas não estava sendo usado.
- **Simplificação da Lógica**:
    1. Remover a chamada pesada para `itemsAlocacaoService.listar()`.
    2. Usar diretamente o `equipamentoId` vindo do item de devolução.
    3. Replicar a lógica de "Enriquecimento" do `detalhes-alocacao`: buscar Modelos e Tipos primeiro, e depois buscar os detalhes de cada equipamento individualmente para garantir que Marca, Modelo e Nº de Série apareçam sempre.

Com isso, a tela de Detalhes da Devolução ficará tão rápida e completa quanto a de Alocação.