# Site da disciplina de Economia Matemática

Site estático (MkDocs Material) publicado no GitHub Pages. Não precisa de instalar nada no computador: acrescenta-se uma aula pelo próprio GitHub, e o site atualiza-se sozinho em 1 a 2 minutos.

## Publicar uma aula nova

1. Em `docs/aulas/`, cria uma pasta nova, por exemplo `aula-06`.
2. Copia para lá o modelo `modelo/aula-XX/index.md` e os ficheiros da aula (PDF, folhas, etc.).
3. Edita o `index.md`: título, data, objetivos e o nome dos PDFs nas ligações.
4. Acrescenta uma linha à tabela de `docs/aulas/index.md` e uma linha ao menu, em `mkdocs.yml` (copia a linha da Aula 5 e muda o número e a pasta).
5. **Commit changes.** O separador *Actions* mostra a publicação; quando fica verde, o site está atualizado.

Pelo navegador cabem ficheiros até cerca de 25 MB; para ficheiros maiores, usa o GitHub Desktop ou liga a um vídeo alojado noutro sítio.

## Mudar o texto de uma página

Abre o ficheiro `.md` no GitHub, clica no lápis, edita e faz *Commit changes*.

## Ativar o GitHub Pages (uma vez)

*Settings → Pages → Build and deployment → Source: GitHub Actions.*

## O que NÃO deve ir para este repositório

O site e o repositório são **públicos**. Não coloques soluções de provas futuras, listas de alunos, notas, nem livros e artigos protegidos por direitos de autor.

## Ver o site no computador (opcional)

```
pip install -r requirements.txt
mkdocs serve
```
