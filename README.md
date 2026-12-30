# NETGROWER — hub

**No ar em https://www.netgrower.com.br**

Site estático (GitHub Pages) com:

- **Radar RDC**: feed lido de `data/rdc.json`, atualizado toda semana por um agente.
- **Diário de avanços**: lido de `data/avancos.json`. Para adicionar um avanço, edite esse arquivo.
- Montagens com micro (ESP32, Raspberry Pi) e peças 3D.

## Publicar

Settings › Pages › Source: *Deploy from a branch* · `main` · `/ (root)`.

## Formato do `data/rdc.json`

```json
{
  "atualizado_em": "AAAA-MM-DD",
  "itens": [
    { "tag": "NOVA RDC", "data": "dd/mm/aaaa", "titulo": "...", "resumo": "...", "fonte": "https://..." }
  ]
}
```

Itens mais novos primeiro. Os resumos são informativos; a norma vale pela fonte oficial.
