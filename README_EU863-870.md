# Estimador LoRaWAN EU863-870

Esta variante adapta el estimador de gateways de b-konnet a la configuraci�n EU863-870 definida por LoRa Alliance RP002-1.0.5. El programa es un modelo de planificaci�n de capacidad y cobertura; no configura radios ni certifica equipos.

## Ejecuci�n

```powershell
pip install -r requirements.txt
streamlit run gateway_estimation_eu868.py
```

## Perfil incluido

- Canales obligatorios: 868.1, 868.3 y 868.5 MHz; LoRa 125 kHz, DR0-DR5 (SF12-SF7).
- RX1: misma frecuencia del uplink y mismo DR con RX1DROffset=0.
- RX2 predeterminado: 869.525 MHz, DR0 (SF12, 125 kHz).
- Potencia m�xima LoRaWAN predeterminada: +16 dBm EIRP. El valor nacional y la subbanda concreta pueden imponer otro m�ximo.
- Sin l�mite de dwell time de 400 ms de AU915. El modelo deja esa comprobaci�n desactivada para EU863-870.
- Comprueba duty cycle de 1% para los canales obligatorios/RX1 (868.0-868.6 MHz) y 10% para RX2 (869.4-869.65 MHz). Separa el airtime uplink por nodo y el downlink por gateway.
- El c�lculo de gateways incluye el mayor entre capacidad uplink, carga de ACK, bloqueo RX y capacidad downlink bajo duty cycle.

## L�mites del modelo y normativa

RP002-1.0.5 tambi�n define DR6 (SF7/250 kHz), DR7 (FSK), DR8-DR11 (LR-FHSS) y DR12-DR13 (SF6/SF5). Esta versi�n solo estima LoRa DR0-DR5; no seleccione ni extrapole resultados a esos modos opcionales. El equipo, firmware, servidor de red y plan de canales deben soportar y negociar esos DR antes de usarlos.

Las restricciones ETSI dependen de la subbanda. Entre ellas est�n 863-865 MHz (0.1%), 865-868 MHz (1%), 868.0-868.6 MHz (1%), 868.7-869.2 MHz (0.1%), 869.4-869.65 MHz (10%) y 869.7-870 MHz (1%), con l�mites de potencia ERP distintos. El programa solo emite en el plan obligatorio 868.1/868.3/868.5 y RX2 869.525; no modela canales personalizados en las dem�s subbandas ni controles LBT/AFA. No cambie el plan de canales sin agregar su subbanda, potencia y acceso al medio al modelo.

El +16 dBm de RP002 es el MaxEIRP LoRaWAN predeterminado, no una autorizaci�n universal. ETSI expresa algunos l�mites en ERP, mientras que el control del estimador compara EIRP; convierta las unidades y aplique el l�mite nacional aplicable. La banda EU863-870 est� definida para jurisdicciones que aplican el marco ETSI; usarla en Chile requiere verificar primero la normativa y autorizaci�n SUBTEL vigente.

Fuentes primarias: [LoRa Alliance RP002-1.0.5](https://resources.lora-alliance.org/home/rp002-1-0-5-lorawan-regional-parameters) y [ETSI EN 300 220-2 V3.3.1](https://www.etsi.org/deliver/etsi_en/300200_300299/30022002/03.03.01_30/en_30022002v030301va.pdf).
