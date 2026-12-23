# Informações sobre o formulário do QT


## Botões (QPushButton)

- btn_abrir
- btn_abrir_pdf
- btn_dados_finais
- btn_salvar
- btn_vetor_temp
- btn_az_down_ln
- btn_az_recal_tabela
- btn_az_up_ln
- btn_add_vert_ini_az
- btn_remove_vert_ini_az
- btn_add_ln_az
- btn_remove_ln_az
- btn_add_ln_cor
- btn_remove_ln_cor
- btn_limp_form
- btn_sigef_import
- btn_import_tab_az_ia
- btn_up_cor
- btn_down_cor
- btn_up_az
- btn_down_az

## label (QLabel)

- lbl_area
- lbl_data_titulo
- lbl_data_analise
- lbl_obs
- lbl_municipio
- lbl_num_lote
- lbl_num_titulo
- lbl_nome_lote
- lbl_titulado
- lbl_uf
- lbl_arquivo
- lbl_processo
- lbl_gleba

## campos linha (QLineEdit)

- processo
- gleba
- num_titulo
- num_lote
- nome_lote
- titulado
- area
- uf
- municipio
- coord_este_ini
- coord_norte_ini
- vertice_ini
- graus
- minutos
- segundos
- distancia
- vertice_az
- confrontante_az
- num_lote_az
- vertice_cor
- este_cor
- norte_cor
- confrontante_cor
- lote_vizinho_cor

## Data (QDateEdit)

- data_titulo
- data_analise

## Check box (QCheckBox)

- chkbox_sigef
- ckb_erro_linear

## campo de texto (QTextEdit)

- obs

## combobox (QComboBox)

- planilha_status

## abas (QTabWidget) (QWidget)

- azimute
- coordenadas

## tabelas (QTableWidget)

- tbl_azimute
- tbl_coordenada

crie as funções:

"""
def calc_azimute_decimal(self, graus, minutos, segundos):
    azimute_decimal = graus + (minutos / 60.0) + (segundos / 3600.0)
    return azimute_decimal

def calc_delta_este(self, azimute_decimal, distancia):
    delta_este = math.sin(math.radians(azimute_decimal)) * distancia
    return delta_este
    
def calc_delta_norte(self, azimute_decimal, distancia):
    delta_norte = math.cos(math.radians(azimute_decimal)) * distancia
    return delta_norte

def calcula_coodenada_seguinte(este_ini, norte_inicial, delta_este, delta_norte):
    este_pos = este_ini + delta_este
    norte_pos = norte_ini + delta_norte
    return este_pos, norte_pos
"""
o método disparado pelo "btn_add_ln_az" deve pegar as informações dos campos [graus, minutos, segundos, distancia, vertice_az, confrontante_az, num_lote_az] e calcular os campos azimute_decimal, delta_este, delta_norte utilizando as funções acima descritas e calcular as coordenadas com base na linha anterior da tabela e a função "calcula_coodenada_seguinte".

inclua na função do btn_add_ln_az a limpesa dos campos [graus, minutos, segundos, distancia, vertice_az, confrontante_az, num_lote_az] após o clique e mova o cursor para o campo graus para uma nova inclusão.

modifique o botão "btn_remove_ln_az" para iniciar desabilitado, ficando habilitado quando uma linha da "tbl_azimute" for selecionada, voltando a ficar desabilitado se a seleção for removida. Ao ser clicado, o "btn_remove_ln_az" deve apagar a linha selecionada e recalcular a linhas abaixo conforme descrito para os cálculos do "btn_add_ln_az" sem haver adição de nova linha na tabela.

seguindo a mesma lógica, o "btn_az_recal_tabela" deve ficar desabilitado, sendo habilitado com a seleção de uma linha da tabela, e aplicar o recalculo a linhas abaixo conforme descrito para os cálculos do "btn_add_ln_az" sem haver adição de nova linha na tabela.

com base na função que gera os arquivos temporários de ponto, linha e polígono, modifique para que possa gerar também com as informações da tabela "tbl_azimute" sendo que não poderá ser preenchido as duas tabelas ao mesmo tempo. Quando uma começar a ser alimentada a outra aba deve ser desabilitada.

crie uma função "arquivos_finais" que abra uma janela de diálogo de arquivo para o usuário informar um local de salvamento. A função deve criar um diretório com o nome_padrao já usado no código, criar um arquivo gpkg com o nome_padrao com as camadas de ponto, linha e poligono seguindo a mesma lógica da criação dos arquivos temporários. Deve ser salvo na mesma pasta a cópia do arquivo pdf e o arquivo txt. Os arquivos finais será um diretório com um arquivo .txt, um arquivo .pdf, e um arquivo .gpkg com as camadas vetorieais salvas nele.

---
# ReconGeo - Plugin para QGIS com Interface Qt5

Plugin base desenvolvido para o **QGIS 3**, projetado para permitir edição visual e manual de janelas diretamente no **Qt Designer** sem necessidade de compilação intermediária com `pyuic5`.

---

## 📁 Estrutura de Arquivos

```text
recongeo/
├── __init__.py                # Ponto de entrada do QGIS (função classFactory)
├── icon.png                   # Ícone do plugin na barra de ferramentas e menu
├── metadata.txt               # Metadados do plugin lidos pelo QGIS
├── recongeo.py                # Lógica principal do plugin (ciclo de vida e ações)
├── recongeo_dialog.py         # Classe Python do diálogo (carrega dinamicamente o .ui)
├── recongeo_dialog_base.ui    # Arquivo de interface XML editável no Qt Designer
└── README.md                  # Este guia
```

---

## 🎨 Como Editar a Janela no Qt Designer

O arquivo [recongeo_dialog_base.ui](recongeo_dialog_base.ui) é um arquivo nativo do Qt Designer.

1. Abra o **Qt Designer** no seu sistema:
   ```bash
   designer recongeo_dialog_base.ui
   ```
   *(Ou abra o Qt Designer pelo menu de aplicativos e vá em `Arquivo -> Abrir`)*

2. No Qt Designer você pode:
   - Adicionar novos botões (`QPushButton`), caixas de seleção (`QComboBox`, `QCheckBox`), campos de texto (`QLineEdit`, `QSpinBox`), etc.
   - Definir o `objectName` de cada elemento (ex: `meuBotao`, `comboCamadas`).
   - Salvar as alterações (`Ctrl + S`).

3. **Acesso aos novos widgets no Python**:
   - Graças ao uso de `uic.loadUiType` no [recongeo_dialog.py](recongeo_dialog.py), qualquer widget adicionado com um `objectName` estará imediatamente disponível em `self.<objectName>`.
   - Por exemplo, se você adicionar um botão com `objectName="btnProcessar"`, no método `__init__` do `ReconGeoDialog` você pode simplesmente fazer:
     ```python
     self.btnProcessar.clicked.connect(self.sua_funcao)
     ```

---

### README ANTIGO ####

## 🚀 Como Instalar e Testar no QGIS

### 1. Criar Link Simbólico para a pasta de plugins do QGIS

Para não precisar copiar os arquivos toda vez que fizer uma alteração, crie um link simbólico apontando para a pasta de plugins do seu perfil no QGIS:

```bash
# Para Linux:
mkdir -p ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/
ln -s "/home/isr/Documentos/arquivos/recongeo" ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/recongeo
```

### 2. Ativar o Plugin no QGIS

1. Abra o **QGIS**.
2. Vá no menu superior: **Complementos (Plugins) -> Gerenciar e Instalar Complementos...**
3. Na aba **Instalados**, marque a caixa de seleção ao lado de **ReconGeo**.
4. O ícone do plugin aparecerá na barra de ferramentas e também no menu **Complementos -> ReconGeo -> Abrir ReconGeo**.

---

## ⚡ Dica de Produtividade: Plugin Reloader

Durante o desenvolvimento, instale o complemento **Plugin Reloader** diretamente pelo Gerenciador de Complementos do QGIS:
- Com ele, ao alterar o código Python ou salvar o `.ui` no Qt Designer, basta pressionar a tecla de atalho configurada (ou clicar no ícone do Plugin Reloader) para recarregar o plugin instantaneamente, sem precisar fechar e reabrir o QGIS!

## Documentação ReconGeo

[ReconGeo Doc](https://isr4elely.github.io/recongeo/)

---
