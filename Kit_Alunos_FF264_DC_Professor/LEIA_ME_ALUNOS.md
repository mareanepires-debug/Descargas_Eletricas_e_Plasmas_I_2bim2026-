# FF-264 — Oficina: modelo global 0D de uma descarga DC em argônio (kit dos alunos)

Este kit contém:

| Arquivo | Para que serve |
|---|---|
| `FF264_Oficina_DC_Argonio_ALUNOS.ipynb` | Caderno Google Colab com o modelo **quase pronto**: você preenche 6 lacunas físicas (A–F) e roda a campanha do exame |
| `Apostila_FF264_Modelo_DC_Argonio_revisada.docx` | Teoria (caps. 1–13), exame (cap. 14) e oficina com os Exercícios A–F (cap. 15) |
| `FF264_Aula_Oficina_Modelo_Global_DC_Argonio_revisada.pptx` | Slides da aula |
| `VERIFICACOES_ORIENTADAS.txt` | Checklist antes da entrega |
| `requirements.txt` | Só para quem quiser rodar no próprio computador |

**Você não precisa saber programar.** O solver, os gráficos, as tabelas e os testes já estão prontos.

## Como começar (Google Colab, nada para instalar)

1. Acesse <https://colab.research.google.com> → *Arquivo → Fazer upload de notebook* → `FF264_Oficina_DC_Argonio_ALUNOS.ipynb`.
2. Execute as células **na ordem** (Shift + Enter). Células marcadas com ⚙️ só se executam; **não as edite**.
3. Rode o **aquecimento A → B → C** e troque `k2` para 20 para ver a diferença entre BDF e RK45.
4. Resolva no papel os **Exercícios A–F** do capítulo 15 da apostila. Em seguida, substitua cada `None` das células ✏️ pela expressão correspondente e execute o verificador ▶️ logo abaixo. Ele aponta erros típicos (sinal invertido, unidade, fator 2).
5. Com as seis lacunas aprovadas, a seção 2.1 deve reproduzir o caso nominal: nₑ ≈ 6,02×10¹⁵ m⁻³, Tₑ ≈ 1,659 eV, V_d ≈ 502,5 V, I_d ≈ 7,38 mA.
6. Na seção 2.2, defina `GRUPO` (1 a 6) e rode as seções **C1–C5**. Cada uma gera os CSVs e as figuras do relatório, com o número do grupo no nome.

| Grupo |            G1 |  G2 |  G3 |  G4 |  G5 |  G6 |
|---|---|         | ----|-----|-----|-----|-----|-----|
| Pressão (mTorr) | 100 | 150 | 250 | 300 | 350 | 400 |

No Colab, os arquivos gerados aparecem no painel *Arquivos* (ícone de pasta, à esquerda). Os CSVs também são baixados automaticamente.

## Rodar localmente (opcional)

```bash
python -m pip install -r requirements.txt
jupyter notebook FF264_Oficina_DC_Argonio_ALUNOS.ipynb
```

## Entregáveis (capítulo 14)

Relatório (PDF ou DOCX) com as deduções e a tabela lacuna → equação → unidades; o caderno `.ipynb` **executado do início ao fim**; os CSVs das seções C2, C4 e C5; e as figuras com unidades.

**Importante:** o modelo é pós-ignição. Ele não calcula a ruptura de Townsend/Paschen, perfis de bainha nem a EEDF real, e seus coeficientes são parametrizações didáticas. Um caso classificado como "sem solução positiva" **não** é uma tensão experimental de extinção ou de ruptura.
