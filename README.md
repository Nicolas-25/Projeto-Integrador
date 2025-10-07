
# Rifas App (Vite + React)

Este projeto entrega o ranking & dashboard de rifas com:
- Top 3, setas de movimentação **com número de posições** (verde ↑ / vermelho ↓);
- Tabela semanal com **rótulo da semana exibida**;
- Bônus de pontos: +5 por pacotes de 50 (ajustável), +3 por consistência (3 semanas seguidas);
- Barra de progresso, metas e gráfico de linhas (Recharts);
- Entrada rápida por **Mês + Semana** (buckets 01-04, 05-11, 12-18, 19-25, 26-último dia);
- Persistência: LocalStorage, importação de **Google Sheets (CSV publicado)**, e envio via **Apps Script**.

## Rodando localmente
```bash
npm i
npm run dev
```

## Deploy na Vercel
1) Suba este projeto para um repositório (GitHub).
2) Acesse https://vercel.com, clique em **New Project** e importe seu repositório.
3) Use os comandos padrão do Vite (build automático). Ao final você terá um **link público**.

## Estrutura de dados
- Cada aluno: `{ name, lastWeekRank?, weeklySales: [{ week: 'AAAA-MM-DD', sold: number }, ...] }`
- O formulário grava por **intervalo semanal** usando o último dia como `week` (compatível com os gráficos).

## Apps Script (gravar no Google Sheets)
Crie um projeto em https://script.google.com e cole:

```js
function doPost(e){
  const ss = SpreadsheetApp.openById('SUA_SHEET_ID');
  const sh = ss.getSheetByName('dados') || ss.insertSheet('dados');
  const body = JSON.parse(e.postData.contents);
  const data = body.data || [];
  sh.clear();
  sh.getRange(1,1,1,3).setValues([["name","week","sold"]]);
  const rows = [];
  data.forEach(p => (p.weeklySales||[]).forEach(w => rows.push([p.name, w.week, w.sold])));
  if(rows.length) sh.getRange(2,1,rows.length,3).setValues(rows);
  return ContentService.createTextOutput(JSON.stringify({ok:true}))
    .setMimeType(ContentService.MimeType.JSON);
}
```

Em **Deploy > New deployment > Web app**, autorize e copie a URL. Cole no campo do app e clique **Enviar dados**.
