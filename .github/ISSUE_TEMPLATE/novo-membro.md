---
name: Novo membro
about: Passos para incluir um novo membro (professor, estudante, pós-doutorando ou ex-membro) no site
title: "Novo membro: "
labels: ""
---

# Adicionando um novo membro

Cada membro do laboratório (professores, estudantes, pós-doutorandos e ex-membros) tem uma pasta própria em `authors/`. A pasta contém dois arquivos: `index.md` (os dados e a biografia do membro) e `profile.jpg` (a foto). A página de membros (`/members/`) e as listas de publicações são geradas automaticamente a partir desses arquivos, então você nunca precisa editar `members.md` ou as páginas de publicação para incluir uma pessoa.

## 1. Crie a pasta

Use o nome da pessoa em minúsculas, trocando os espaços por hífens e removendo os acentos:

```
authors/
  nome-sobrenome/
    index.md
    profile.jpg
```

Exemplos: `authors/vitor-costa/`, `authors/thiago-magalhaes/`, `authors/joao-vitor-bicalho/`.

O nome da pasta vira o endereço da página: `/authors/nome-sobrenome/`.

## 2. Crie o index.md

Copie o bloco abaixo para `authors/nome-sobrenome/index.md` e preencha. O cabeçalho (a parte entre as linhas `---`) contém os dados. Tudo depois dele é a biografia.

```markdown
---
layout: author
permalink: /authors/nome-sobrenome/
author_name: "Nome Sobrenome"
title: "Nome Sobrenome"
role: "undergrad"
alumni: false
homepage: ""
dblp: ""
lattes: ""
csindexbr: ""
aliases:
  - "Nome do Meio Sobrenome"
profiles:
  - label: "GitHub"
    url: "https://github.com/usuario"
---

## Sobre

Texto curto da biografia em Markdown. Opcional.
```

### Campos

| Campo | Obrigatório | O que faz |
|---|---|---|
| `layout` | sim | Sempre `author`. |
| `permalink` | sim | Sempre `/authors/<nome-da-pasta>/`, igual ao nome da pasta. |
| `author_name` | sim | Nome exibido na página de membros e na página do autor. É o nome principal. |
| `title` | sim | Igual ao `author_name`. |
| `role` | sim, exceto para ex-membros que só têm tese | Papel atual. Um dos valores: `faculty`, `postdoc`, `phd`, `msc`, `undergrad`. Define a seção da página de membros. |
| `alumni` | não | Use `true` quando a pessoa saiu do laboratório. Veja a seção 4. |
| `homepage`, `dblp`, `lattes`, `csindexbr` | não | Links de perfil. Deixe `""` quando não souber. Aparecem como botões na página do autor e como links no cartão de membro. |
| `aliases` | não | Outras grafias do nome usadas em publicações ou teses (por exemplo, o nome completo, o nome sem acentos ou um sobrenome de casada). Todo autor de publicação ou de tese que combine com `author_name` ou com um alias é ligado a esta página. Use `[]` quando não houver. |
| `profiles` | não | Links extras de perfil (GitHub, Google Scholar, ORCID, ResearchGate, LinkedIn, X, ...). Cada item tem um `label` e uma `url`. |

A biografia (tudo depois do cabeçalho) pode conter Markdown. Estudantes normalmente só precisam de uma seção *Sobre* curta, ou de nada.

### Papéis

| Valor de `role` | Seção na página de membros |
|---|---|
| `faculty` | Professores |
| `postdoc` | Pós-doutorandos |
| `phd` | Estudantes de doutorado |
| `msc` | Estudantes de mestrado |
| `undergrad` | Estudantes de graduação |

Cada seção só aparece quando tem pelo menos uma pessoa atual.

## 3. Adicione o profile.jpg (a foto)

- Nome do arquivo: exatamente `profile.jpg`, na mesma pasta do `index.md`.
- Formato: JPEG (`.jpg`). Não é recomendado renomear um PNG para `.jpg`; converta antes.
- Formato da imagem: quadrada. O site a recorta em círculo, então mantenha o rosto centralizado. Um recorte de cerca de 400 × 400 pixels ou maior fica bem; imagens menores ficam borradas.
- Tamanho do arquivo: mantenha pequeno (algumas centenas de KB no máximo).

Onde a foto aparece:
- a foto redonda grande no topo da página do autor (cerca de 140 px);
- a foto redonda no cartão de membro na página de membros (cerca de 96 px);
- a foto redonda pequena nos cartões de ex-membros (cerca de 80 px).

Se o arquivo não existir, o site mostra uma silhueta cinza padrão. Nada quebra, então a foto pode ser adicionada depois.

## 4. Ex-membros

Uma pessoa vai para a seção **Ex-membros** (Alumni), e deixa de aparecer em uma seção atual, em um destes casos:

1. **Tem uma tese no laboratório e não está mais no laboratório.** Não defina nada no `index.md` além dos `aliases` que correspondam ao nome do autor da tese. Os selos da tese (mestrado ou doutorado, com o ano) aparecem no cartão automaticamente. Nenhum rótulo de papel é mostrado.
2. **É ex-membro sem tese cadastrada.** Defina `alumni: true` e mantenha o último `role`. O cartão mostra "Former" seguido do último papel, por exemplo *Former undergraduate* ou *Former MSc student*.

Para uma pessoa com tese, confirme que o nome do autor da tese corresponde a `author_name` ou a um dos `aliases`; caso contrário, os selos não aparecem.

Definir `alumni: true` para alguém que ainda tem tese é permitido, mas então o cartão mostra apenas os selos, sem o rótulo "Former".

## Checklist

- [ ] A pasta `authors/nome-sobrenome/` existe
- [ ] O `index.md` tem `layout`, `permalink`, `author_name`, `title`
- [ ] `role` está definido (exceto para ex-membro que só tem tese)
- [ ] `alumni: true` só para quem saiu do laboratório
- [ ] `aliases` lista todas as outras grafias usadas em publicações ou teses
- [ ] `profile.jpg` é um JPEG quadrado, ou foi omitido para usar a silhueta padrão
