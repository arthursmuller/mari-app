# Projeto 75
PWA estático, HTML/CSS/JS, IndexedDB. Sem dependências.

## Publicação
Crie um repositório GitHub, copie os arquivos (inclusive .github), configure Settings > Pages > Build and deployment > Source: GitHub Actions. Faça push para main. A URL aparece em Actions e Pages. No Safari do iPhone: Compartilhar > Adicionar à Tela de Início.

## Local
`python3 -m http.server 8080` e abra http://localhost:8080. Não use file://.

## Dados
IndexedDB: banco projeto75, versão 1, store records, chave state. Metas e registros por data. Backup JSON no Perfil. Dados locais podem ser apagados pelo navegador; não há sincronização. Diário inicial separado do código público: importe o JSON privado fornecido no Perfil. Não publique esse backup.

## IA opcional
Configure um endpoint HTTPS no formulário de refeição. Ele deve aceitar POST JSON {photo, description}, com foto JPEG em data URL, e retornar JSON {name,kcal,protein,carbs,fat,notes}. Configure CORS para a origem do Pages, autenticação e limites no servidor. Não coloque chaves no frontend. Sem endpoint, registro manual funciona offline. Não há notificações automáticas.

Metas são referências ajustáveis, não limites rígidos. Estimativas de refeições precisam de revisão.
