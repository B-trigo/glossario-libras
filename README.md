# Glossário em Libras — como adicionar vídeos

O site mostra os vídeos para todos os visitantes. Para editar o conteúdo, entre na sua conta do GitHub e altere os arquivos deste repositório. Não existe senha de administrador dentro do site: quem não tem acesso de escrita ao repositório não consegue publicar alterações.

## Adicionar um vídeo do Google Drive (mais fácil)

1. No Google Drive, abra o vídeo e escolha **Compartilhar**.
2. Em **Acesso geral**, selecione **Qualquer pessoa com o link** e deixe como **Leitor**. Sem essa permissão, os visitantes podem não conseguir assistir.
3. Copie o link do vídeo. Ele pode ser parecido com `https://drive.google.com/file/d/ID_DO_VIDEO/view?usp=sharing`.
4. Abra `videos.json` neste repositório e clique no lápis (**Edit this file**).
5. Acrescente um item no formato abaixo, separando os itens com vírgula:

```json
{
  "term": "Saudação",
  "link": "COLE_AQUI_O_LINK_DO_GOOGLE_DRIVE"
}
```

6. Clique em **Commit changes**. Depois que o GitHub Pages atualizar, o novo símbolo aparece no site e abre o vídeo dentro da página.

## Usar YouTube ou Vimeo

Cole o link normal do vídeo no campo `link`, seguindo o mesmo formato. O site converte automaticamente para o player incorporado.

## Enviar um arquivo de vídeo ao repositório

1. No repositório, clique em **Add file → Upload files** e envie o arquivo MP4 ou WebM.
2. Confirme com **Commit changes**.
3. Edite `videos.json` e informe o caminho e nome exatos do arquivo em `link`, por exemplo `informatica.mp4.mp4` ou `videos/saudacao.mp4`.

Links para vídeos hospedados externamente costumam ser mais práticos para arquivos grandes.

## Regras rápidas do `videos.json`

- Cada item precisa ter `term` (o nome que aparece) e `link` (o link do vídeo).
- Separe itens com vírgula; não coloque vírgula depois do último item.
- Para cadastrar um tópico sem vídeo, use `"link": ""`.
