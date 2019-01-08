# Bem Vindo à Wiki de pyhton-arduino!

Este projecto é "fork" de [https://mjrobot.org/2017/08/12/aprendendo-eletronica-com-o-arduino-e-a-linguagem-scratch-2-0/](https://mjrobot.org/2017/08/12/aprendendo-eletronica-com-o-arduino-e-a-linguagem-scratch-2-0/).
Usei os mesmos materiais e ligações para fazer este projecto. O resto foram novas ideias e compilações....
Para executar este projecto deve seguir os seguintes passos:
1. Possuir ou comprar os materiais e executar as respectivas ligações
2. Obter os programas necessários. São todos de código fonte aberta excepto mBlock(grátis).
3. Programe como quiser ou faça uma cópia ainda melhor e partilhe.

# Lista de materiais (BOM)
    1. 1 Arduino UNO ou equivalente
    2. 2 LEDs (vermelho e azul)
    3. 1 Botão de Pressão
    4. 1 LDR – Resistência Variável com a Luminosidade
    5. 1 LM35 – Sensor de Temperatura
    6. 1 HC-SR501 – Passive Infrared Sensor (PIR)
    7. 3 Resistências: 2x 10Ω e 1x 220Ω
    8. 1 Buzzer
    9. 1 HC-SR04 Sensor Ultrassónico
    10. 1 Micro Servo 9G de 180º 
    11. Cabos de ligação
    12.  1 Breadboard


![Componentes](https://github.com/labF212/pyhton-arduino/blob/master/componentes.png)

<dl>
	<dd>
	<table width="559" cellpadding="0" cellspacing="0" style="page-break-before: auto; page-break-after: auto; page-break-inside: auto">
		<col width="470">
		<col width="87">
		<tr>
			<td width="470" bgcolor="#009353" style="background: #009353" style="border-top: 1px solid #009353; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><b><span style="text-decoration: none"><font color="#ffffff">Sensores e Actuadores</span></span></b></font></font></font></p>
			</td>
			<td width="87" bgcolor="#009353" style="background: #009353" style="border-top: 1px solid #009353; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><b><span style="text-decoration: none"><font color="#ffffff">Lista
				de pinos I/O</span></span></b></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" style="background: transparent" style="border-top: none; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">LED
				→  Saída digital: ON / OFF</span></span></font></font></font></p>
			</td>
			<td width="87" style="background: transparent" style="border-top: none; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">DO13</span></span></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" bgcolor="#dddddd" style="background: #dddddd" style="border-top: none; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">PwmLED
				→ Saída analógica: usando o PWM, variamos o brilho do LED</span></span></font></font></font></p>
			</td>
			<td width="87" bgcolor="#dddddd" style="background: #dddddd" style="border-top: none; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">DO9</span></span></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" style="background: transparent" style="border-top: none; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">Push-Button
				→ Entrada digital: ON / OFF</span></span></font></font></font></p>
			</td>
			<td width="87" style="background: transparent" style="border-top: none; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">DO2</span></span></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" bgcolor="#dddddd" style="background: #dddddd" style="border-top: none; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">LDR
				→ Entrada analógica: medição de luz</span></span></font></font></font></p>
			</td>
			<td width="87" bgcolor="#dddddd" style="background: #dddddd" style="border-top: none; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">AI1</span></span></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" style="background: transparent" style="border-top: none; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">Temp
				→ Entrada analógica: medição de temperatura</span></span></font></font></font></p>
			</td>
			<td width="87" style="background: transparent" style="border-top: none; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">AI2</span></span></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" bgcolor="#dddddd" style="background: #dddddd" style="border-top: none; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">PIR
				→ Entrada digital: sensor de movimento (ON / OFF)</span></span></font></font></font></p>
			</td>
			<td width="87" bgcolor="#dddddd" style="background: #dddddd" style="border-top: none; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">DI3</span></span></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" style="background: transparent" style="border-top: none; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">Buzzer
				→ Saída analógica: criação de tons musicais</span></span></font></font></font></p>
			</td>
			<td width="87" style="background: transparent" style="border-top: none; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">DO0</span></span></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" bgcolor="#dddddd" style="background: #dddddd" style="border-top: none; border-bottom: none; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">Sonar
				→ Entrada / Saída: medição de distância</span></span></font></font></font></p>
			</td>
			<td width="87" bgcolor="#dddddd" style="background: #dddddd" style="border-top: none; border-bottom: none; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">DI12</span></span></font></font></font></p>
			</td>
		</tr>
		<tr valign="top">
			<td width="470" style="background: transparent" style="border-top: none; border-bottom: 1px solid #009353; border-left: 1px solid #009353; border-right: none; padding: 0cm">
				<p align="left" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">Servo
				→ Controlo de movimento para um servo motor de 180º</span></span></font></font></font></p>
			</td>
			<td width="87" style="background: transparent" style="border-top: none; border-bottom: 1px solid #009353; border-left: none; border-right: 1px solid #009353; padding: 0cm">
				<p align="center" style="border: none; padding: 0cm; font-variant: normal; letter-spacing: normal; font-style: normal; font-weight: normal; orphans: 2; widows: 2; text-decoration: none">
				<span style="display: inline-block; border: none; padding: 0cm"><font face="Liberation Sans, sans-serif"><font size="3" style="font-size: 12pt"><span style="text-decoration: none"><font color="#000000">DO10</span></span></font></font></font></p>
			</td>
		</tr>
	</table>
</dl>
<h2>Esquema de Ligações</h2>

![Connection Diagram](https://cdn.instructables.com/FN1/DJK7/J5SFXVLT/FN1DJK7J5SFXVLT.MEDIUM.jpg)