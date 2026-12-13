# Meu Banco de Horas

Aplicação web simples para registrar horários de entrada e saída, acompanhar horas trabalhadas e controlar o saldo do banco de horas.

O sistema funciona diretamente no navegador, sem instalação, servidor ou banco de dados externo. Os registros ficam salvos localmente no navegador por meio do `localStorage`.

## Funcionalidades

- Registro diário dos horários de ponto.
- Edição e exclusão de registros.
- Cálculo automático de horas trabalhadas, horas previstas e saldo diário.
- Painel com saldo do mês e saldo acumulado.
- Relatório mensal e consulta de todo o histórico.
- Campo de observações por dia.
- Impressão do relatório.
- Exportação e importação de backup em JSON.
- Interface responsiva para computador e celular.
- Funcionamento offline após o arquivo ser aberto/carregado.

## Jornada de trabalho

O sistema considera duas regras de jornada, aplicadas automaticamente conforme a data do registro.

### Até 13/12/2026

| Dia | Horário | Jornada prevista |
|---|---|---:|
| Segunda a sexta | 07:30–11:30 e 13:30–17:30 | 8h |
| Sábado | 08:00–12:00 | 4h |
| Domingo | Sem expediente | 0h |

### A partir de 14/12/2026

| Dia | Horário | Jornada prevista |
|---|---|---:|
| Segunda a sexta | 07:30–11:00 e 12:36–17:30 | 8h24 |
| Sábado | Sem expediente | 0h |
| Domingo | Sem expediente | 0h |

A jornada nova corresponde a 42 horas semanais. A regra antiga é mantida para que os registros anteriores à mudança continuem sendo calculados conforme a jornada vigente na época.

> **Observação:** a regra antiga de segunda a sexta considera 8 horas previstas por dia, com intervalo de 2 horas. O sistema calcula o tempo efetivamente trabalhado a partir dos horários informados; não presume automaticamente horários de ponto.

## Como usar

### Executar localmente

1. Baixe o arquivo `meu_banco_de_horas_atualizado.html` (ou o arquivo HTML principal do projeto).
2. Abra-o em um navegador moderno, como Google Chrome, Microsoft Edge ou Firefox.
3. Selecione a data e informe os horários registrados.
4. Salve o registro para atualizar os indicadores e relatórios.

Não é necessário instalar dependências.

### Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Adicione o arquivo HTML do sistema à raiz do repositório.
3. Opcionalmente, renomeie o arquivo principal para `index.html`.
4. Acesse **Settings → Pages** no repositório.
5. Em **Build and deployment**, selecione a publicação a partir da branch desejada e da pasta `/ (root)`.
6. Salve e aguarde a publicação do endereço informado pelo GitHub.

Depois de publicado, o sistema poderá ser acessado pelo navegador. Cada navegador/dispositivo mantém seu próprio armazenamento local.

## Armazenamento e backup

Os dados são armazenados no `localStorage` do navegador.

Isso significa que:

- Os registros não são enviados automaticamente para um servidor.
- Os dados ficam vinculados ao navegador e ao dispositivo utilizados.
- Abrir o sistema em outro navegador ou dispositivo não transfere os registros.
- Limpar os dados do site/navegador pode apagar o histórico.

**Faça backups regularmente:**

1. Clique em **Exportar backup** para baixar um arquivo JSON.
2. Guarde esse arquivo em um local seguro.
3. Para recuperar os dados, abra o sistema e use **Importar backup**.

A importação substitui os registros que tenham a mesma data pelos dados do backup importado.

## Regras de cálculo

- O tempo trabalhado é calculado a partir dos intervalos entre entrada e saída.
- O saldo diário é a diferença entre horas trabalhadas e horas previstas.
- O saldo mensal soma os saldos dos registros daquele mês.
- O saldo acumulado soma os saldos de todo o histórico cadastrado.
- Dias sem registro não geram débito automaticamente. Isso evita presumir faltas, feriados, férias ou folgas.
- Registros incompletos ou com horários inválidos devem ser corrigidos para que o cálculo represente corretamente a jornada.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- LocalStorage
- JSON para backup e restauração

## Limitações

- Não há sincronização automática entre dispositivos.
- Não há autenticação de usuários ou armazenamento em nuvem.
- Os dados dependem da preservação do armazenamento do navegador.
- O sistema é uma ferramenta pessoal de acompanhamento e não substitui o espelho oficial de ponto ou os controles formais da empresa.

## Licença

Defina aqui a licença de distribuição desejada para o projeto. Se pretende permitir reutilização e modificações, considere adicionar um arquivo `LICENSE` com uma licença de código aberto, como MIT.
