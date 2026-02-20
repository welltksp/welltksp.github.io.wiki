# 🫀 Simulador de ECG

## 🚧 Status do Projeto: Em Desenvolvimento

| Área | Status |
|------|--------|
| Hardware | ✅ Concluído |
| Firmware | ✅ Concluído |
| Caixa/Invólucro | ⏳ Em design |
| Testes de certificação | ⏳ Pendente |

---

## 📊 Especificações Técnicas

| Parâmetro | Especificação |
|-----------|---------------|
| **Microcontrolador** | ATmega328P (@16MHz) |
| **DAC** | DAC0808 (8 bits) |
| **Display** | LCD 16x2 |
| **Controles** | 4 botões (liga/desliga, up, down, select) |
| **Faixa de BPM** | 10 a 200 bpm (passos de 10 bpm) |
| **Ganhos disponíveis** | N, N/2, 2N |
| **Alimentação** | Bateria interna 18650 + step-up 5V |
| **Recarga** | USB-C com BMS integrada |
| **Indicador visual** | LED sincronizado com BPM |
| **Auto power-off** | Configurável via menu (5, 10, 15 min) |
| **Modo economia** | Sim |

---

## 🎛️ Funcionalidades Implementadas

✅ **Sinais cardíacos:** Complexo QRS com morfologia realista  
✅ **Sinais de teste:** Onda quadrada de 1mV (calibração)  
✅ **Sinais de interferência:** Senóides de 50Hz e 60Hz (teste de filtros)  
✅ **Ajuste de BPM:** Botões up/down (10 a 200 bpm)  
✅ **Seleção de ganho:** N, N/2, 2N via menu  
✅ **Display LCD 16x2:** Mostra BPM, ganho e status da bateria  
✅ **LED indicador:** Pisca no ritmo cardíaco configurado  
✅ **Auto power-off:** Programável para economia de bateria  
✅ **Modo economia:** Reduz consumo quando ativo  
✅ **Recarga USB-C:** Com BMS integrada para proteção da bateria  

---

## 🎯 Sinais Disponíveis

| Tipo de Sinal | Aplicação |
|---------------|-----------|
| **Complexo QRS** | Simulação de batimentos cardíacos normais |
| **Onda quadrada 1mV** | Calibração de equipamentos |
| **Senóide 50Hz** | Teste de rejeição de filtros de rede |
| **Senóide 60Hz** | Teste de rejeição de filtros de rede |

*Mais sinais patológicos serão adicionados em futuras atualizações.*

---

## 🖼️ Fotos do Protótipo

*[Espaço reservado para fotos das placas e montagem]* 

- Placa principal com ATmega328P e DAC0808
- Conjunto com display LCD e botões
- Bateria interna 18650
- Testes com osciloscópio

---

## 🔧 Como usar (versão atual - placa nua)

### 1. Alimentação
A bateria interna já vem conectada. Para recarregar, utilize a entrada USB-C.

### 2. Ligar
Pressione o botão **liga/desliga** por 2 segundos.

### 3. Selecionar tipo de sinal
- Pressione **SELECT** para entrar no menu
- Navegue até "Tipo de Sinal"
- Escolha entre: QRS, 1mV, 50Hz ou 60Hz
- Pressione SELECT para confirmar

### 4. Ajustar BPM (apenas no modo QRS)
Use **UP** para aumentar e **DOWN** para diminuir.

### 5. Selecionar ganho
- No menu, vá até "Ganho"
- Escolha N, N/2 ou 2N
- Pressione SELECT para confirmar

### 6. Saída do sinal
O sinal selecionado está disponível no conector de saída. Conecte a um osciloscópio, monitor cardíaco ou equipamento sob teste.

---

## 🔜 Próximos Passos

- [ ] Finalizar design da caixa (impressão 3D)
- [ ] Adicionar mais sinais patológicos (arritmias, fibrilação, etc.)
- [ ] Testes de bancada com invólucro
- [ ] Preparar manual do usuário final
- [ ] Primeira batch para testes com clientes
- [ ] Certificações necessárias

---

## 📞 Interessado no projeto?

Para mais informações, parcerias ou pré-encomendas:

| Contato | |
|---------|-|
| **Email** | contato@qrsengenharia.com |
| **Telefone** | +55 (11) 95811-8676 |
| **Site** | [www.qrsengenharia.com](https://www.qrsengenharia.com) |

---

## 📄 Nota
Este equipamento é um produto em desenvolvimento pela QRS Engenharia. 
Especificações sujeitas a alterações sem aviso prévio.