# Padrão visual VoidCraft — pacote único por edição

Ao criar ou modificar uma textura, modelo ou ícone, siga este fluxo:

1. Trabalhe sobre a última versão unificada aprovada de cada edição (Java e Bedrock). Preserve todos os modelos, aliases, caminhos, namespaces e texturas em uso.
2. Integre os recursos novos aos pacotes completos, sem enviar pacotes de sobreposição adicionais. Atualize os mapeamentos de item somente para os carriers e seletores efetivamente usados pelo servidor. O atlas Bedrock deve conter todas as chaves e respectivas imagens.
3. Valide estrutura, JSON/modelos, referências de textura, IDs únicos, manifestos, integridade ZIP/MCPACK, colisões e hashes. Teste visualmente no cliente Java e Bedrock antes de homologar uma mudança funcional. Recurso visual candidato não equivale a funcionalidade liberada.
4. Publique a versão completa Java e Bedrock, junto ao manifesto e SHA de ambos, no mesmo commit. Não inclua plugins privados, credenciais, configurações internas, registros ou dados de jogadores. Mantenha a versão anterior recuperável.
5. Na janela autorizada de manutenção: configure somente um pacote Java nativo obrigatório e um pacote Bedrock unificado, sem reenviar overlays no login. Atualize os validadores de hash/recebimento e os mapeamentos em uma única manutenção. Remova os pacotes ativos redundantes da pasta de envio, guardando-os no backup. Não altere autenticação ou regras de acesso.
6. Confirme o hash oferecido e recebido, a quantidade de pacotes por edição, a renderização real e a funcionalidade dos itens. Se qualquer verificação crítica falhar, restaure a versão anterior. Nunca declarar homologação sem a evidência do cliente.
