<p align="center">
  <img src="assets/capa.jpg" alt="Semana Copilot: Agente de IA para Compras, código-fonte para download" width="100%">
</p>

# Agente de Compras para Microsoft Copilot Studio

[![Baixar a solution](https://img.shields.io/badge/baixar-solution%20.zip-0969da)](https://github.com/Raphael-Camaro/agente-de-compras-copilot-studio/raw/main/solution/AgenteDeCompras_1_0_0_0_unmanaged.zip)
[![Assistir a live](https://img.shields.io/badge/assistir-live%20no%20YouTube-6e7781)](https://www.youtube.com/watch?v=odjK4PUib5k)
[![Ler o artigo](https://img.shields.io/badge/ler-artigo%20no%20LinkedIn-6e7781)](https://www.linkedin.com/pulse/agente-de-compras-microsoft-copilot-studio-extra%C3%A7%C3%A3o-propostas-camaro-3yj3f/)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-6e7781)](LICENSE)

[![Site](https://img.shields.io/badge/site-camarotecnologia.com-111111?style=for-the-badge)](https://www.camarotecnologia.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Raphael%20Camaro-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raphael-camaro-powerplatform)
[![LinkedIn da Camaro](https://img.shields.io/badge/LinkedIn-Camaro%20Tecnologia-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/90780098)
[![Zap do comercial](https://img.shields.io/badge/Zap-(11)%2091944--0800-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5511919440800)
[![E-mail do comercial](https://img.shields.io/badge/e--mail-comercial%40camarotecnologia.com-555555?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:comercial@camarotecnologia.com)
[![YouTube](https://img.shields.io/badge/YouTube-Camaro%20Tecnologia-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@camarotecnologia)

Fala aí, camarada!

Este é o agente que eu construí ao vivo no primeiro dia da Semana Copilot. Deixei tudo aqui para você baixar, importar no seu ambiente e abrir peça por peça.

Agente de exemplo, completo e pronto para importar, que transforma a proposta comercial de um fornecedor (PDF) em uma Solicitação de Compra em Word, com conferência da política de compras e registro no Dataverse.

Foi construído como material de estudo: dá para importar, abrir cada peça e entender como um agente de processo é montado no Copilot Studio.

Todos os dados são fictícios (empresa Contoso, fornecedores e pessoas inventados).

## O que o agente faz

1. O usuário envia o PDF da proposta do fornecedor.
2. Um prompt de IA lê o PDF e devolve os dados em JSON: fornecedor, CNPJ, valor, prazo, condição de pagamento.
3. O agente sugere a conta contábil a partir da categoria de despesa.
4. O agente aplica o checklist da política de compras: alçada de aprovação, três cotações, previsão em orçamento.
5. O usuário revisa e corrige tudo em um Adaptive Card.
6. Um agent flow grava a solicitação no Dataverse, preenche o template Word, salva o documento no SharePoint e devolve o link.

## O que tem no repositório

| Pasta | Conteúdo |
|---|---|
| `solution/` | A solution para importar. Use `AgenteDeCompras_1_0_0_0_unmanaged.zip` para estudar e editar. O arquivo `..._managed.zip` é a versão fechada, como iria para produção. |
| `codigo-fonte/agente/` | Instruções do agente, a fonte de conhecimento, o prompt `ExtrairProposta` e a chamada do agent flow. |
| `codigo-fonte/topicos/` | Os 19 tópicos em YAML, o mesmo texto do editor de código do Copilot Studio. |
| `codigo-fonte/flow/` | O agent flow `Gerar Solicitacao de Compra` em JSON. |
| `codigo-fonte/tabela/` | As colunas da tabela `cam_solicitacaocompra` (CSV, abre no Excel). |
| `codigo-fonte/testes/` | Os 11 casos de teste do agente. |
| `src/` | A solution desempacotada com `pac solution unpack`, no formato usado para versionar em Git. |
| `sharepoint/` | O que vai para o seu SharePoint: o template Word da solicitação e a política de compras em PDF. |
| `propostas-exemplo/` | Três propostas fictícias de fornecedores em PDF, para você testar o agente. |

## Peças do agente

| Peça | Nome | Para que serve |
|---|---|---|
| Tópico | Nova Solicitação de Compra | Recebe o PDF e inicia o processo. |
| Prompt | ExtrairProposta | Extrai os dados da proposta em JSON. |
| Tópico | Derivar Conta Contábil | Sugere a conta a partir da categoria de despesa. |
| Tópico | Conformidade | Aplica o checklist da política. |
| Tópico | Mostrar Card da Solicitação | Mostra o resumo em Adaptive Card. |
| Tópico | Revisar e Editar | Deixa o usuário corrigir os campos. |
| Tópico | Gerar Documento | Chama o agent flow e devolve o link. |
| Agent flow | Gerar Solicitacao de Compra | Grava no Dataverse, preenche o Word e salva no SharePoint. |
| Tabela | Solicitação de Compra (`cam_solicitacaocompra`) | Guarda cada solicitação. |
| Conhecimento | Politica | A política de compras, usada nas respostas. |

## Pré-requisitos

- Um ambiente Power Platform com Dataverse onde você possa importar solutions (um ambiente Developer gratuito serve).
- Licença ou trial do Microsoft Copilot Studio.
- Um site do SharePoint onde você possa criar pastas e enviar arquivos.
- Contas com acesso aos conectores Microsoft Dataverse, Word Online (Business) e SharePoint. O Word Online (Business) é um conector premium.

## Como instalar

### 1. Prepare o SharePoint

Em uma biblioteca de documentos do seu site, crie a pasta `Agente de Compras` com três subpastas e envie os arquivos da pasta `sharepoint/` deste repositório:

| Subpasta | O que enviar |
|---|---|
| `Modelos` | `Template-Solicitacao-de-Compra.docx` |
| `Politica` | `Politica-de-Compras-Contoso_Rev01.pdf` |
| `Solicitacoes` | Nada. É onde o agente vai salvar os documentos gerados. |

### 2. Importe a solution

1. Abra `make.powerapps.com` e escolha o ambiente.
2. Em **Solutions**, clique em **Import solution** e selecione `solution/AgenteDeCompras_1_0_0_0_unmanaged.zip`.
3. Na etapa **Connections**, confira se as três conexões aparecem com o sinal verde: **Microsoft Dataverse**, **Word Online (Business)** e **SharePoint**. Se alguma não tiver, crie pela própria tela.
4. Clique em **Import** e aguarde. Leva de dois a três minutos.

No fim aparece um aviso amarelo dizendo que a solution foi importada, mas que um flow pode não ter sido ligado, com a mensagem `GetFileSchema failed with status code NotFound` ou "O arquivo selecionado não existe". Pode ficar tranquilo, é esperado: o flow vem apontando para um template de exemplo que não existe no seu SharePoint. O passo 3 resolve isso.

### 3. Aponte o agent flow para o seu SharePoint

O flow vem com endereços de exemplo (`contoso.sharepoint.com`) que você precisa trocar.

1. Na solution, abra o flow **Gerar Solicitacao de Compra** e clique em **Edit**.
2. Na ação **Populate a Microsoft Word template**, escolha o seu site em **Location**, a sua biblioteca em **Document Library** e o `Template-Solicitacao-de-Compra.docx` em **File**. Confira se os campos do template continuam preenchidos.
3. Na ação **Create file**, escolha o seu site em **Site Address** e a pasta `Solicitacoes` em **Folder Path**.
4. Nas ações **Update a row** e **Respond to the agent**, troque `https://contoso.sharepoint.com/sites/Compras` pelo endereço do seu site na expressão que monta o link do documento.
5. Salve e ligue o flow (**Turn on**).

### 4. Ajuste o agente no Copilot Studio

1. Abra `copilotstudio.microsoft.com`, escolha o ambiente e abra o **Agente de Compras**.
2. Em **Knowledge**, remova a fonte `Politica` e adicione a sua pasta `Politica` do SharePoint.
3. No tópico **Gerar Documento**, troque o endereço de exemplo da pasta `Solicitacoes` pelo seu.
4. Na página **Overview**, confira o modelo. O agente vem configurado com o Claude Sonnet 4.6. Se esse modelo não estiver disponível no seu tenant, ou se o Copilot Studio avisar que ele será aposentado, escolha outro na lista.

### 5. Teste e publique

1. No painel **Test**, anexe um dos PDFs da pasta `propostas-exemplo/` e peça para abrir uma solicitação de compra. O agente lê a proposta e mostra um cartão: escolha projeto, categoria de despesa, centro de custo e origem de pagamento e clique em **Gerar solicitação**. Em cerca de um minuto chega o resumo com o link do documento.
2. Confira a linha nova na tabela **Solicitação de Compra** e o arquivo Word na pasta `Solicitacoes`.
3. Clique em **Publish** e escolha o canal (Teams, Microsoft 365 Copilot).

## Observações

- O prompt `ExtrairProposta` e as respostas do agente consomem créditos do Copilot Studio.
- Esta versão foi testada do início ao fim em um ambiente novo: importação pela tela, flow ligado depois de apontado para o SharePoint e uma conversa completa, do PDF da proposta até o documento Word salvo e a linha gravada no Dataverse.
- O agente usa autenticação Microsoft Entra ID para identificar o usuário. As conexões do flow são as de quem importou a solution.
- É um exemplo de estudo. Revise a política, as alçadas e as contas contábeis antes de usar em um processo real.
- "Contoso" é um nome fictício usado pela Microsoft em exemplos.

## Autor

Raphael Camaro, da [Camaro Tecnologia](https://www.camarotecnologia.com). Mais agentes e conteúdo no meu [perfil do GitHub](https://github.com/Raphael-Camaro), no [LinkedIn](https://www.linkedin.com/in/raphael-camaro-powerplatform) e no [YouTube](https://www.youtube.com/@camarotecnologia).

Se este material te ajudou, deixa uma estrela no repositório e me conta o que você construiu com ele.

## Fale com a gente

Quer isso rodando na sua empresa? A Camaro Tecnologia é Microsoft Solutions Partner em Copilot Studio e Power Platform.

[![Site](https://img.shields.io/badge/site-camarotecnologia.com-111111?style=for-the-badge)](https://www.camarotecnologia.com)
[![Zap do comercial](https://img.shields.io/badge/Zap-(11)%2091944--0800-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5511919440800)
[![E-mail do comercial](https://img.shields.io/badge/e--mail-comercial%40camarotecnologia.com-555555?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:comercial@camarotecnologia.com)

[![Raphael no LinkedIn](https://img.shields.io/badge/LinkedIn-Raphael%20Camaro-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raphael-camaro-powerplatform)
[![Camaro no LinkedIn](https://img.shields.io/badge/LinkedIn-Camaro%20Tecnologia-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/90780098)
[![YouTube](https://img.shields.io/badge/YouTube-Camaro%20Tecnologia-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@camarotecnologia)

## Licença

MIT. Veja o arquivo `LICENSE`.

Abração!
