# Roteiro da apresentação prática

O professor exige que **os 3 integrantes participem e dominem a implementação**. Sugestão de
divisão: cada um conduz uma parte da demonstração **e** responde sobre o código daquela parte.

| Quem | Parte | Arquivos que deve saber explicar |
|------|-------|----------------------------------|
| Luiz Eduardo | Passos 1–2: certificado e assinatura | `certs.py`, `signer.py`, `pdfio.py` |
| Henrique | Passos 3–4: Adobe + validação | `validator.py`, `cms.py`, `der.py` |
| Marcus | Passos 5–7: adulteração, confiança e teoria | `tamper.py`, `trust.py`, explicação final |

> Troquem as divisões como preferirem — o importante é todos terem lido TODO o código.
> Façam o ensaio completo antes, **inclusive abrindo o PDF no Adobe Acrobat Reader** (veja o final).

## Preparação (antes de começar)

```bash
source .venv/bin/activate
rm -rf certificados confiaveis          # começa do zero
```

## Passo 1 — Gerar um novo certificado (obrigatório nº 29)

```bash
python -m pdfsign gerar-cert --nome "Luiz Eduardo" --org "Faculdade X" --estado GO \
    --cidade "Rio Verde" --email luiz@exemplo.com --bits 2048 --dias 365 --saida certificados
```

**Mostrar/explicar:** chave RSA de 2048 bits; titular e validade; `Emissor == Titular` (autoassinado);
o `.p12` é a chave privada protegida por senha, o `.pem/.cer` é só o certificado público.

## Passo 2 — Assinar um PDF (nº 30)

```bash
python -m pdfsign assinar exemplos/contrato_exemplo.pdf --cert certificados/luiz_eduardo.p12 \
    --motivo "Concordo com os termos" --visivel
```

**Mostrar:** o tamanho passou de ~2 KB para ~36 KB (original preservado + revisão anexada) e a
`ByteRange`. **Explicar:** o espaço reservado de 16 KB para o CMS é preenchido depois de calcular o hash.

## Passo 3 — Abrir em ferramenta externa (nº 31)

Abrir `exemplos/contrato_exemplo_assinado.pdf` no **Adobe Acrobat Reader** → painel *Assinaturas*.
Mostrar o assinante, o certificado e o aviso de "identidade desconhecida" (porque é autoassinado).

## Passo 4 — Validar com a própria aplicação (nº 32)

```bash
python -m pdfsign validar exemplos/contrato_exemplo_assinado.pdf
```

**Mostrar** os três blocos: `[1]` hash calculado = hash assinado → VÁLIDA; `[2]` ÍNTEGRO; `[3]`
AUTOASSINADO (não confiável) — **e os dados do certificado**.

## Passo 5 — Modificar o PDF após assinar (nº 33) e ver a detecção (nº 34)

```bash
# (a) alteração de conteúdo dentro da área assinada
python -m pdfsign adulterar exemplos/contrato_exemplo_assinado.pdf --modo bytes -o /tmp/alterado.pdf
python -m pdfsign validar /tmp/alterado.pdf
```
Resultado esperado: **hashes DIFERENTES → assinatura INVÁLIDA**.

```bash
# (b) alteração "salva por cima" (nova revisão do arquivo)
python -m pdfsign adulterar exemplos/contrato_exemplo_assinado.pdf --modo incremental -o /tmp/alterado2.pdf
python -m pdfsign validar /tmp/alterado2.pdf
```
Resultado esperado: assinatura criptograficamente VÁLIDA (os bytes assinados não mudaram), mas
**INTEGRIDADE COMPROMETIDA** — lista que a `/Contents` da página mudou e surgiu um novo fluxo de conteúdo.

Opcional: editar o PDF assinado num editor qualquer (ou com um editor de texto) e validar.

## Passo 6 — Assinatura inválida ≠ certificado não confiável

```bash
python -m pdfsign validar exemplos/contrato_exemplo_assinado.pdf --confiar certificados/luiz_eduardo.pem
```
O bloco `[3]` passa de AUTOASSINADO para **CONFIÁVEL** sem mudar `[1]`. Conclusão: confiança e
validade são perguntas diferentes. (Opcional: `gerar-cert --ac` + `--emissor` para mostrar
"sem cadeia de confiança reconhecida".)

## Passo 7 — Explicar o papel de cada elemento (nº 35)

* **Função hash (SHA-256):** resume o documento em 32 bytes. Qualquer mudança de 1 bit produz um hash
  totalmente diferente. Dá **integridade**. Assinar o hash é mais barato do que assinar o arquivo todo.
* **Chave privada:** só o assinante a possui. É usada para **assinar** o hash (RSA). Dá **autenticidade
  e não-repúdio**: só quem tem a chave privada consegue produzir aquela assinatura.
* **Chave pública:** qualquer um pode ter. Serve para **verificar** a assinatura — se confere, foi
  produzida pela chave privada correspondente e sobre aquele hash.
* **Certificado X.509:** documento que **vincula a chave pública a uma identidade** (nome, validade,
  uso da chave) e é assinado por um emissor. Sem ele, a chave pública seria apenas um número anônimo.
* **Autoassinado × cadeia de confiança:** em um certificado autoassinado o titular atesta a si mesmo;
  só é confiável se você decidir confiar. Numa PKI real, uma Autoridade Certificadora que você já confia
  assina o certificado (cadeia leaf → AC → raiz).

Fluxo: `PDF → SHA-256 → assina com chave privada → CMS (assinatura + certificado) embutido no PDF`.
Validação: `recalcular hash → comparar → verificar assinatura com a chave pública do certificado → avaliar confiança`.

## Perguntas prováveis (e onde está a resposta no código)

**Por que o `/Contents` fica fora da `ByteRange`?** A assinatura não pode assinar a si mesma. O hash cobre
tudo, exceto o valor hexadecimal onde a assinatura será gravada. → `signer.py` (passo 3/4).

**O que é a atualização incremental e por que preserva o original?** Os bytes originais não são
reescritos; objetos novos e uma nova xref são anexados ao final. → `pdfio.anexar_revisao`.

**O que é assinado de fato: o documento ou o hash?** O CMS tem `signedAttrs` (tipo, data, `messageDigest`
= hash do documento); a assinatura RSA é calculada sobre esses atributos. A validação confere as duas
coisas: hash do documento = `messageDigest` **e** assinatura sobre `signedAttrs`. → `cms.verify_signer`.

**Como vocês detectam alteração depois da assinatura se o hash ainda confere?** Comparam os bytes até o
fim da área assinada com o arquivo completo: se há bytes extras, abrem as duas versões e comparam objeto a
objeto (ignorando apenas campos de assinatura/formulário). → `validator._analisar_revisao_posterior`.

**Por que o Adobe/aplicação diz "não confiável" se a assinatura é válida?** Porque o certificado é
autoassinado e não está no repositório de confiança. → `trust.avaliar`.

**Por que RSA ≥ 2048?** Chaves menores são consideradas fracas; o código recusa. → `certs.gerar_certificado`.

**Onde a chave privada fica guardada?** Num `.p12` cifrado por senha; nunca em claro nem no repositório
(`.gitignore`). → `certs.exportar`.

**E se alguém trocar a assinatura por outra de outro certificado?** A nova assinatura não conferiria
com o hash do documento (ou seria de outro assinante, com outro certificado). Há teste para isso
(`test_troca_do_certificado_invalida`).

**Limitações?** Sem LCR/OCSP, sem carimbo do tempo, sem ICP-Brasil (ver README).

## Checklist final

- [ ] O repositório GitHub está **público** e contém: código, README, integrantes, PDFs de exemplo,
      certificado público de exemplo, `requirements.txt`.
- [ ] Nenhum `.p12`, `.key` ou senha foi enviado (`git ls-files | grep -E "p12|key"` deve ser vazio).
- [ ] Ensaiaram a demonstração do zero, em um clone limpo do repositório.
- [ ] Testaram o PDF assinado no **Adobe Acrobat Reader** (computador usado na apresentação).
- [ ] Todos leram e entendem todos os arquivos de `pdfsign/`.
