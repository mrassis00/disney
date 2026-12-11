# CONTEXTO COMPLETO PARA ANTIGRAVITY (HANDOFF MACBOOK PRO — ORLANDO 2026)

> **Instrução para o Agente no MacBook:** Leia este arquivo + `CHECKPOINT_RETOMADA.md` antes de fazer qualquer alteração. Se a pasta local privada `viajar/` estiver presente na raiz do projeto, ela contém os PDFs de imigração, ingressos, mapas A3, cupons privados (`07_Cupons_Dining_Dollars_PRIVADO.md`) e o histórico da conversa original (`08_HANDOFF_ANTIGRAVITY_MAC/transcript.jsonl`). **NUNCA faça `git add` na pasta `viajar/`** (ela está no `.gitignore` para não expor dados pessoais no GitHub público).

## 1. Perfil da Família & Regras Inegociáveis
- **Família:** Marcelo, Thalita, **Miguel (7 anos, `1,32 m`)** e **Isabela (5 anos, `1,19 m`)**.
- **Objetivo da viagem:** Experiência mágica para as crianças (Marcelo já foi 6x a Orlando). Fotos com personagens são prioridade na Disney; atrações radicais pesadas são **apenas para Marcelo via Single Rider gratuito** (sem pagar Single Pass).
- **Preferências Críticas:**
  - **Isabela:** **A Pequena Sereia (Ariel)** é a princesa favorita (**MANDATÓRIO** brinquedo + foto no MK e musical no HS); ama princesas (*Princess Fairytale Hall*, *Bela*, *Anna & Elsa*) e *Casa Mágica da Gabby*. **NÃO** ir na *Haunted Mansion*.
  - **Miguel:** Ama carros (*Test Track 3.0*, *Amphicars*, *Relâmpago McQueen*, *Daytona Speedway*), *Indiana Jones* (**MANDATÓRIO**), *MIB*, *Transformers*, *Blue (Raptor)* e *Super Nintendo World*.
  - **Harry Potter & Star Wars:** Crianças ainda não ligam — Harry Potter reduzido a passagem rápida (dragão cuspindo fogo) e Star Wars (*Rise of the Resistance* / *Millennium Falcon*) apenas para Marcelo no Single Rider.
  - **Água:** **ZERO atrações que molham** (*Popeye*, *Dudley*, *Fyre Drill*, *Kali River Rapids*, *Infinity Falls*, *Congo River Rapids* fora do roteiro!).
  - **Clima:** Frente fria prevista em Orlando de **`15/12` a `18/12`** (mínimas `7°C–10°C`, especialmente Magic Kingdom `16/12` à noite!).
  - **Segurança Infantil:** 2 AirTags novos (`Miguel` e `Isabela`) compartilhados com a Thalita (escondidos nas palmilhas) + pulseiras com números americanos `+1` da Airalo.

## 2. Logística Confirmada (`11/12` a `31/12/2026`)
- **Ida (`11/12`, Sex):** Saída `16h30` de Caçapava (Rua Aspen, 759) com **Tio Carlos** na Equinox 2019 ➔ GRU T3 (`18h45`, Premier Access, 4 malas grandes + booster despachado grátis; na cabine: CPAP isento + 2 Power Banks Anker + 2 fones JBL + documentos) ➔ **Visa Infinite Lounge (`19h45–21h20`)** (`Isabela` grátis < 6a; 3 acessos Visa: 2 Marcelo + 1 Thalita) ➔ Voo **United `UA 860`** (`22h25`, assentos `33A/B, 34A/B`).
- **Conexão & Chegada (`12/12`, Sáb):** Pouso Washington **`IAD`** (`06h30`) ➔ Museu da NASA Udvar-Hazy (`10h–13h30`) ➔ **Turkish Airlines Lounge (`14h53–17h00`, Concourse B, Portão B43)** (`Marcelo + Miguel` grátis via United Premier Gold + `Thalita + Isabela` nos 2 acessos do Mastercard Black do Marcelo) ➔ Voo **`UA 1140`** (`17h53`, assentos `22C/D/E/F`) ➔ Pouso Tampa **`TPA`** (`20h30`) ➔ SUV Chevrolet Traverse **Avis** (`27988757BR6` / Rentcars `X4X9T9M`) ➔ **Homewood Suites by Hilton I-Drive** (`8745 International Dr`, café + estacionamento grátis) + retirar **BOB Duallie (`#6638`, Lin Rentals)**.
- **Volta (`31/12`, Qui):** Deixar **BOB Duallie no Bell Stand às `07h00`** ➔ Avis MCO `15h30` ➔ **The Club MCO (`16h15–18h05`, Terminal B, Airside 4, perto Portão 91)** (`3` acessos restantes da Thalita [2 Master + 1 Visa] + 1 avulso ~US$ 35) ➔ **Delta `DL 1742`** (`18h45`) ➔ Conexão rápida **Atlanta `ATL`** (`20h30–22h05`, Plane Train até Concourse F) ➔ **`DL 0269`** (`22h05`). **Bagagem Delta Gold Medallion:** 2 malas despachadas de **23 kg**/pessoa (8 malas / 184 kg) + 1 carry-on + 1 item pessoal/pessoa.
- **Restaurantes Confirmados:** Hard Rock Cafe (`13/12` 19h, `#1713319`), TGI Fridays (`18/12` 19h, `8955 I-Drive`), Carrabba’s (`19/12` 19h, `8355 I-Drive` ICON Park), Sharks Underwater Grill (`27/12` 12h15, `#E31TX2`), T-REX Cafe (`30/12` 12h15, `#356332604425`).
- **Conectividade & Financeiro:** 2 eSIMs **Airalo `Change+` (20 GB + número `+1` + chamadas/SMS)** instalados; Chase **`US$ 13.230,69`** + **`US$ 105`** espécie (**`US$ 7.716,62`** livres); cartão Chase já cadastrado no *My Disney Experience* e *Universal App*; app **SIMON** ativo para outlets.

## 3. Como Atualizar e Publicar o Web App a partir do MacBook
- **Arquivos principais do Web App:** `index.html` e `app_roteiro_orlando.html` (manter **idênticos**!).
- **Service Worker (`sw.js`):** Sempre incrementar `CACHE_NAME` (atualmente `'orlando-2026-v33'` ➔ `'orlando-2026-v34'`, etc.) para o iPhone baixar a nova versão offline.
- **Publicar no GitHub Pages (`https://mrassis00.github.io/disney/`):**
  ```bash
  git add index.html app_roteiro_orlando.html sw.js CHECKPOINT_RETOMADA.md
  git commit -m "Update itinerary from Orlando"
  git push origin main
  ```
- **Regra de ouro de privacidade:** `viajar/`, `imprimir/`, `congo/` e `passport/` estão no `.gitignore` e nunca devem ser enviados ao repositório público.
