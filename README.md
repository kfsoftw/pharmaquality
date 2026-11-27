# pharmaquality.com.br

Página principal do PharmaQ, publicada pelo GitHub Pages (branch `main`, raiz).

- `index.html`: página única com os botões **Entrar** e **Criar conta**, que levam ao sistema em `https://app.pharmaquality.com.br` (hospedado no Render).
- `CNAME`: domínio personalizado `pharmaquality.com.br`.

## DNS (Cloudflare)

O DNS do domínio está no Cloudflare. Domínio raiz `pharmaquality.com.br`, registros A para o GitHub Pages, **com o proxy desligado (nuvem cinza)** para o GitHub emitir o certificado HTTPS:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

`www` (CNAME, proxy desligado) → `kfsoftw.github.io`

`app` (CNAME) → endereço do serviço no Render, configurado também como domínio personalizado no painel do Render.
