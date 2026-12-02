---
impacto: nada_mudou
secao: corrigido
titulo: A publicação das imagens volta a funcionar no fork (nome do dono em minúsculas)
---

A conferência do BUILD_ID que chegou do upstream na 1.129.0 montava o endereço da imagem com o nome do dono como está no GitHub (`KIRAzinx566`), e o Docker recusa maiúsculas. Por isso as imagens da 2.14.0 não foram publicadas. Agora o nome vai em minúsculas, como no resto do workflow.
