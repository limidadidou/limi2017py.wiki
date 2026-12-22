# 📚 Wiki — Módulo `limi2017`

Documentação oficial de todos os comandos disponíveis na biblioteca Python `limi2017`.

---

## 📦 Índice Rápido

| Comando | Descrição |
| :--- | :--- |
| `limi2017.jogar()` | Inicia o menu de mini-jogos (`map1`, `map2`, `map3`). |
| `limi2017.musica(ficheiro)` | Reproduz um ficheiro de áudio usando `pygame`. |
| `limi2017.limpar()` | Limpa o ecrã do terminal (Windows ou Linux/macOS). |
| `limi2017.bomdia()` | Imprime uma mensagem de boas-vindas. |
| `limi2017.dizer(texto)` | Imprime um texto personalizado no terminal. |
| `limi2017.encodar(texto)` | Codifica um texto usando a cifra ROT13. |
| `limi2017.descodar(texto)` | Descodifica um texto em ROT13. |
| `limi2017.servidor(porta)` | Inicia um servidor HTTP local na porta indicada. |
| `limi2017.curl(website)` | Faz um pedido HTTP GET e devolve o conteúdo em texto. |

---

## 🚀 Como importar

### Importação normal (ficheiro local)
```python
import limi2017

limi2017.bomdia()
```

### Requisitos
* **Python 3.x**
* **pygame** *(opcional — necessário apenas para `limi2017.musica()`)*:
  ```bash
  pip install pygame
  ```

---

## 🛠️ Referência de Comandos

### `limi2017.jogar()`
Abre um menu interativo no terminal com 3 mini-jogos (mapas).

* **Parâmetros:** Nenhum.
* **Retorno:** Nenhum.

**Mapas disponíveis:**
1. **`map1` (Conta matemática):** Pede para resolver a expressão `1+1*2/5*9*6*3*2*2*2*5*6*5*6*5*6*6*3*6*8*5*6*5*6*5*5*0*1*5*0`. A resposta esperada no código é `"1"`. Se errar, limpa o ecrã e tenta novamente.
2. **`map2` (Adivinha a palavra):** Escolhe uma palavra/número aleatório da lista (`banana`, `carro`, `7`, `Lara`, `com`, `do`, `de`, `por`, `porque`, `velocidade`, `cheiro`, `e`, `escola`, `pera`) até o jogador acertar. *(Nota: a palavra aleatória é sorteada de novo a cada tentativa.)*
3. **`map3` (Multiplicação por zero):** Pergunta quanto é `100000...*0`. A resposta correta é `"0"`.

**Exemplo:**
```python
limi2017.jogar()
```

---

### `limi2017.musica(ficheiro)`
Inicializa o `pygame` e começa a reproduzir o ficheiro de áudio indicado.

* **Parâmetros:**
  * `ficheiro` (`str`): Caminho para o ficheiro de áudio (ex.: `"musica.mp3"` ou `"som.wav"`).
* **Retorno:** Nenhum.
* **Dependência:** Requer a biblioteca `pygame` instalada.

**Exemplo:**
```python
limi2017.musica("C:/Musicas/som.mp3")
```

---

### `limi2017.limpar()`
Limpa o terminal automaticamente, detetando o sistema operativo (`cls` no Windows, `clear` em Linux/macOS).

* **Parâmetros:** Nenhum.
* **Retorno:** Nenhum.

**Exemplo:**
```python
limi2017.limpar()
```

---

### `limi2017.bomdia()`
Exibe a mensagem `"bem vindo!!!"` no terminal.

* **Parâmetros:** Nenhum.
* **Retorno:** Nenhum.

**Exemplo:**
```python
limi2017.bomdia()
# Saída: bem vindo!!!
```

---

### `limi2017.dizer(texto)`
Exibe no terminal o texto passado como argumento.

* **Parâmetros:**
  * `texto` (`any`): Texto ou valor a imprimir.
* **Retorno:** Nenhum.

**Exemplo:**
```python
limi2017.dizer("Olá, mundo!")
# Saída: Olá, mundo!
```

---

### `limi2017.encodar(texto)`
Codifica uma string usando **ROT13** e imprime o resultado.

* **Parâmetros:**
  * `texto` (`str`): Texto original a codificar.
* **Retorno:** Nenhum *(imprime diretamente no terminal)*.

**Exemplo:**
```python
limi2017.encodar("ola")
# Saída: byn
```

---

### `limi2017.descodar(texto)`
Descodifica uma string previamente codificada em **ROT13** e imprime o resultado.

* **Parâmetros:**
  * `texto` (`str`): Texto em ROT13.
* **Retorno:** Nenhum *(imprime diretamente no terminal)*.

**Exemplo:**
```python
limi2017.descodar("byn")
# Saída: ola
```

---

### `limi2017.servidor(porta)`
Inicia um servidor web HTTP simples na porta especificada usando `http.server.SimpleHTTPRequestHandler`.

* **Parâmetros:**
  * `porta` (`int`): Número da porta onde o servidor ficará à escuta (ex.: `8000`).
* **Retorno:** Nenhum *(bloqueia a execução enquanto o servidor estiver ativo)*.
* **Nota:** Embora a mensagem no ecrã mostre `C:/windows/system32/`, o servidor partilha na realidade a **pasta atual** onde o Python foi iniciado.

**Exemplo:**
```python
limi2017.servidor(8000)
# Acede em: http://localhost:8000
```

---

### `limi2017.curl(website)`
Faz um pedido HTTP GET para o endereço indicado e devolve o corpo da resposta descodificado em UTF-8.

* **Parâmetros:**
  * `website` (`str`): URL completa (incluindo `http://` ou `https://`).
* **Retorno:** `str` — Conteúdo da resposta da página.
* **Nota:** Alguns sites que não usam UTF-8 (ex.: ISO-8859-1 / Latin-1) podem gerar `UnicodeDecodeError`. Para evitar isso, recomenda-se usar `resp.read().decode("utf-8", errors="replace")`.

**Exemplo:**
```python
html = limi2017.curl("https://example.com")
print(html)
```