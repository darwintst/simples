import streamlit as st

st.set_page_config(page_title="Simples Serviços - Orçador Inteligente", page_icon="🛠️", layout="centered")

# Custom Styling
st.markdown("""
    <style>
    .main-title { font-size: 26px; font-weight: bold; color: #1F497D; margin-bottom: 20px; }
    .section-title { font-size: 18px; font-weight: bold; color: #2E6B9E; margin-top: 15px; margin-bottom: 10px; }
    .total-box { background-color: #F0F4F8; padding: 15px; border-radius: 8px; border-left: 5px solid #1F497D; margin-top: 20px; }
    </style>
""", unsafe_allow_html=True)

st.markdown('<div class="main-title">🛠️ Simples Serviços - Calculadora de Orçamento Justo</div>', unsafe_allow_html=True)

# 1. DADOS DO CLIENTE E DESLOCAMENTO
st.markdown('<div class="section-title">📍 Logística e Deslocamento</div>', unsafe_allow_html=True)
col1, col2 = st.columns(2)
with col1:
    nome_cliente = st.text_input("Nome do Cliente", "João Silva")
with col2:
    whatsapp_cliente = st.text_input("WhatsApp do Cliente", "")

col3, col4 = st.columns(2)
with col3:
    distancia = st.number_input("Distância até o cliente (KM, ida e volta)", min_value=0.0, value=0.0, step=1.0)
with col4:
    taxa_km = st.number_input("Custo por KM (R$)", min_value=0.0, value=2.50, step=0.50)

custo_deslocamento = distancia * taxa_km

# 2. SELEÇÃO E METRAGEM DOS SERVIÇOS
st.markdown('<div class="section-title">📋 Seleção de Serviços e Metragem</div>', unsafe_allow_html=True)

servicos_selecionados = []
subtotal_servicos = 0.0

# Rote-Rooter / Desentupimento
if st.checkbox("Desentupimento (Rote-Rooter)"):
    tipo_desentupimento = st.selectbox("Tipo de Desentupimento", ["Pia/Tanque (Simples)", "Vaso Sanitário", "Caixa de Gordura/Esgoto"])
    metros_cabo = st.number_input("Metragem de cabo utilizada (se aplicável)", min_value=0, value=0, step=1)
    
    # Base price mapping
    precos_desentupimento = {"Pia/Tanque (Simples)": 120.0, "Vaso Sanitário": 180.0, "Caixa de Gordura/Esgoto": 250.0}
    valor_base = precos_desentupimento[tipo_desentupimento]
    adicional_metro = metros_cabo * 20.0 if metros_cabo > 3 else 0.0 # Exemplo: cobra adicional se passar de 3 metros
    
    total_desentupimento = valor_base + adicional_metro
    subtotal_servicos += total_desentupimento
    servicos_selecionados.append(f"Desentupimento ({tipo_desentupimento})")

# Elétrica Simples
if st.checkbox("Elétrica Simples"):
    tipo_eletrica = st.multiselect("Itens Elétricos", ["Troca de Chuveiro/Resistência", "Instalação de Luminária/Plafon", "Troca de Tomada/Interruptor"])
    valor_eletrica = 0.0
    if "Troca de Chuveiro/Resistência" in tipo_eletrica:
        qtd = st.number_input("Qtd: Chuveiro/Resistência", min_value=1, value=1)
        valor_eletrica += qtd * 90.0
    if "Instalação de Luminária/Plafon" in tipo_eletrica:
        qtd = st.number_input("Qtd: Luminária/Plafon", min_value=1, value=1)
        valor_eletrica += qtd * 60.0
    if "Troca de Tomada/Interruptor" in tipo_eletrica:
        qtd = st.number_input("Qtd: Tomada/Interruptor", min_value=1, value=1)
        valor_eletrica += qtd * 30.0
        
    subtotal_servicos += valor_eletrica
    if tipo_eletrica:
        servicos_selecionados.append("Instalações elétricas simples")

# Impermeabilização de Telhados
if st.checkbox("Impermeabilização de Telhados"):
    tipo_impermeabilizacao = st.radio("Método", ["Por Metro Quadrado (m²)", "Reparo Pontual / Infiltração Específica"])
    if tipo_impermeabilizacao == "Por Metro Quadrado (m²)":
        m2_impermeabilizacao = st.number_input("Área total (m²)", min_value=1.0, value=10.0, step=1.0)
        valor_impermeabilizacao = m2_impermeabilizacao * 45.0
    else:
        valor_impermeabilizacao = st.number_input("Valor fixo do reparo pontual (R$)", min_value=0.0, value=150.0)
        
    subtotal_servicos += valor_impermeabilizacao
    servicos_selecionados.append("Impermeabilização de telhado")

# Pintura Simples
if st.checkbox("Pintura Simples"):
    m2_pintura = st.number_input("Área de pintura (m²)", min_value=0.0, value=0.0, step=5.0)
    portas_janelas = st.number_input("Qtd de portas/portões pequenos", min_value=0, value=0)
    
    valor_pintura = (m2_pintura * 25.0) + (portas_janelas * 180.0)
    subtotal_servicos += valor_pintura
    if valor_pintura > 0:
        servicos_selecionados.append("Serviço de pintura simples")

# Soldagem Simples
if st.checkbox("Soldagem Simples"):
    tipo_solda = st.selectbox("Complexidade da Solda", ["Pequeno Reparo (Dobradiça/Trinco)", "Estrutura Média / Suporte"])
    precos_solda = {"Pequeno Reparo (Dobradiça/Trinco)": 120.0, "Estrutura Média / Suporte": 200.0}
    
    valor_solda = precos_solda[tipo_solda]
    subtotal_servicos += valor_solda
    servicos_selecionados.append("Serviço de soldagem simples")


# 3. FATORES ADICIONAIS DE PRECIFICAÇÃO JUSTA
st.markdown('<div class="section-title">⚖️ Fatores de Dificuldade e Urgência</div>', unsafe_allow_html=True)
col5, col6 = st.columns(2)
with col5:
    dificuldade = st.select_slider("Grau de dificuldade/Acesso ao local", options=["Fácil", "Normal", "Difícil (Altura/Acesso Ruim)"], value="Normal")
with col6:
    urgencia = st.checkbox("Serviço de Emergência / Fora do Horário Comercial")

# Calculando multiplicadores ou adicionais baseados nos fatores
adicional_fatores = 0.0
if dificuldade == "Difícil (Altura/Acesso Ruim)":
    adicional_fatores += subtotal_servicos * 0.20 # +20%
if urgencia:
    adicional_fatores += 80.0 # Taxa fixa de emergência

# 4. CONDICIONANTES DO WHATSAPP
st.markdown('<div class="section-title">⏱️ Prazo e Condições de Pagamento</div>', unsafe_allow_html=True)
col7, col8 = st.columns(2)
with col7:
    prazo = st.text_input("Prazo de Execução", "Imediato (mesmo dia)")
with col8:
    forma_pagamento = st.text_input("Forma de Pagamento", "Pix ou Cartão em até 3x")


# CÁLCULO FINAL
valor_total = subtotal_servicos + custo_descolamento + adicional_fatores

st.markdown(f"""
<div class="total-box">
    <b>Resumo do Cálculo Justo:</b><br>
    • Mão de Obra e Metragem base: R$ {subtotal_servicos:,.2f}<br>
    • Custo de Deslocamento ({distancia} KM): R$ {custo_deslocamento:,.2f}<br>
    • Adicionais (Complexidade/Urgência): R$ {adicional_fatores:,.2f}<br>
    <hr style='margin: 8px 0; border: none; border-top: 1px solid #CCC;'>
    <span style='font-size: 18px; color: #1F497D;'><b>VALOR TOTAL DO TRABALHO: R$ {valor_total:,.2f}</b></span>
</div>
""", unsafe_allow_html=True)


# GENERATE WHATSAPP MESSAGE
st.markdown('<div class="section-title">💬 Mensagem Pronta para o WhatsApp</div>', unsafe_allow_html=True)

mensagem_whatsapp = f"""Olá, *{nome_cliente}*! 😃

Segue o valor do orçamento para o serviço solicitado:

🛠️ *EMPRESA:* Simples Serviços
💰 *VALOR DO TRABALHO:* R$ {valor_total:,.2f}
💳 *FORMA DE PAGAMENTO:* {forma_pagamento}
⏱️ *PRAZO DE EXECUÇÃO:* {prazo}
🔒 *GARANTIA DO SERVIÇO:* 15 dias

Caso esteja de acordo, basta confirmar por aqui para agendarmos! 👍"""

st.text_area("Copie o texto abaixo:", value=mensagem_whatsapp, height=200)

"
