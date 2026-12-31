# Hokutoryu Brasil

Site da Hokutoryu Brasil, em português, espanhol e inglês: https://hokutoryu.com.br

Página estática, sem etapa de build. Tudo está em `index.html`, com as imagens na mesma pasta.

## Ver no computador

```
python3 -m http.server 8000
```

Depois abra http://localhost:8000. O vídeo só toca no modal por http; abrindo o arquivo direto, o YouTube pode recusar.

## Publicação

Projeto na Vercel ligado à branch `main`: cada push atualiza o site.
