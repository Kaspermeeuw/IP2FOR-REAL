---
jupyter:
  jupytext:
    formats: ipynb,md
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.19.5
  kernelspec:
    display_name: Python 3 (ipykernel)
    language: python
    name: python3
---

# Labjournaal buizenproef

## Algemeen
In een jupyter labjournaal maak je gebruik van markdown. Voor veel gebruikte notaties, [check de documentatie](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html).


```python
#import necessary libraries
import matplotlib.pyplot as plt
import numpy as np
from scipy.optimize import curve_fit 
```

**Namen & studentnummer**

-  Kasper Meeuwissen 6838154
-  Hanna Robbens 6844847
-  Birke van den Eijnden 6817505


**Titel van het experiment:**  Koelen van metalen buis


**Datum: 2 december 2026**  


**Doel van het experiment:**  
In dit experiment bepalen we de karakteristieke tijd waarin een metalen buis afkoelt.

In het boek wordt in hoofdstuk 2 geschreven over warmtetransport. Dat kan op drie manieren plaatsvinden. Het is niet eenvoudig om deze drie verschillende vormen uit elkaar te houden. In het vak 'Fysische Transportverschijnselen', dat in het tweede jaar wordt gegeven, zal je zien dat de natuurkunde achter deze verschillende vormen van warmtetransport ook best ingewikkeld is. 

```{exercise}
:label: ex-buis-1
Welke vormen van warmtetransport bestaan er?
```

```{solution} ex-buis-1

```
In deze proef proberen we een inschatting te maken van de ordegrootte van de verschillende vormen van warmtetransport bij de koeling van een metalen buis aan lucht. 

## Voorbereiding

Lees de theorie en de methode sectie. Beantwoord de vragen.


**Theorie:**  

Volgens [Newton's wet van afkoeling](https://nl.wikipedia.org/wiki/Afkoelingswet_van_Newton) is de snelheid waarmee een voorwerp afkoelt evenredig met het verschil in de temperatuur van het voorwerp ($T$) en de omgeving ($T_0$). We kunnen dit schrijven als:

$$
    \dot{Q}(t) = -hA(T(t) - T_0),
$$

waarin 

- $\dot{Q}$ de warmtestroom in $\mathrm{W}$,
- $A$ het oppervlak waardoor koeling optreedt in $\mathrm{m}^2$,
- $h$ de warmteoverdrachtscoëfficiënt in $\mathrm{W/(m^2 K)}$.

Dit levert de differentiaalvergelijking

$$
    C\dot{T}(t) = -hA(T(t) - T_0),
$$

met $C$ de warmtecapaciteit in $\mathrm{J/kg}$. Herschrijven met $\tau = \frac{C}{hA}$ levert:

$$
    -\tau\dot{T}(t) = T(t) - T_0,
$$ (eq:dv1)

met als oplossing:

$$
    T(t) - T_0 = (T(0) - T_0)\text{e}^{-t/\tau}.
$$ (eq:dv1_opl)

We kunnen hieruit dus concluderen dat $\tau$ de karakteristieke tijdsduur is waarin de temperatuur van de buis een factor $\text{e}$ verlaagd ten opzichte van de omgevingstemperatuur. 

```{exercise} Oplossing DV controleren 
:label: ex-buis-2
Controleer bovenstaande door vergelijking [](#eq:dv1_opl) te substitueren in [](#eq:dv1).
```

```{solution} ex-buis-2

```

We zijn hier voor het gemak uitgegaan van een $h$ die onafhankelijk is van de temperatuur. We weten echter dat warmtetransport door straling niet lineair gaat, maar als 

$$
    \dot{Q}_s = \epsilon \sigma A (T^4 - T_0^4).
$$ 

Voor kleine temperatuurverschillen ($\Delta T = T - T_0$) is dit te vereenvoudigen tot

$$
    \dot{Q}_s = \epsilon \sigma A ((T_0+\Delta T)^4 - T_0^4) \approx \epsilon \sigma 4A T_0^3 \Delta T.
$$

Zolang $\Delta T$ relatief klein is ten opzichte van $T_0$, kunnen we $h$ dus inderdaad als een constante beschouwen. 

```{exercise} Uitwerken
:label: ex-buis-3

Laat zien dat bovenstaande geldt door eerst $(T_0+\Delta T)^4$ uit te schrijven, te substitueren en dan te bedenken dat $\Delta T$ klein is en $\Delta T^2$ dus nog kleiner. Je mag natuurlijk ook een Taylor-expansie maken.
```

```{solution} ex-buis-3

```

```{exercise} 
:label: ex-buis-4
Hoe groot is de fout in het warmtetransport door straling die we maken voor het temperatuurbereik waarin we deze proef uitvoeren? (We verwarmen de buis tijdens dit experiment ongeveer 30 graden.)
```

```{solution} ex-buis-4

```



**Meetinstrumenten en instellingen:**  

```{figure} buizenproef.png
:width: 40%

Een van de orientaties van de opstelling.
```

De volgende onderdelen worden bij de opstelling geleverd:

- standaard met twee thermisch geïsoleerde grijparmen
- Drie metalen buizen met los, rond houten deksel
- thermometer (thermokoppel)
- geleidende tape en knijper voor bevestigen thermokoppel op buis
- föhn voor het verhitten van de buid (gedeeld met lokaal)
- (evt) schuifmaat voor bepalen dimensies buis
- (evt) weegschaal voor bepalen massa buis (gedeeld met lokaal)

De temperatuur wordt vaak bepaald met behulp van een thermokoppel. Dit is niets anders dan een verbinding tussen twee draden van een verschillend metaal (of legering). De verschillende elektrische eigenschappen van de metalen zorgt voor een temperatuurafhankelijk spanningsverschil. Door deze elektrische spanning precies te meten, kan je de temperatuur bepalen. Dit is een kwetsbaar type meting, omdat de spanning relatief klein is. 

```{note}
Trek daarom niet aan het thermokoppel en laat het 'balletje' op het einde van de draad netjes contact maken met de buis. 
```

Je kan de meting ook doen met de infraroodsensor van de thermometer, maar oneffenheden op het metaaloppervlak beinvloeden deze meting nogal sterk, zodat dit type meting foutgevoeliger is. 

```{figure} buizenproef1.png
:width: 40%

Een andere orientatie van de buis, en ander materiaal soort.
```


## Uitvoering


**IJking**

Het thermokoppel is al door de fabriek geijkt en de non-lineaire fit voor de berekening van de temperatuur is in de hardware van de thermometer verwerkt. Je hoeft hier niets voor te doen. 

**Methode**  

De sets van buizen variëren elk in 1 van de 4 volgende eigenschappen:

- de diameter van de buis
- de lengte van de buis
- de wanddikte van de buis
- het materiaal van de buis

Kies een set van drie buizen die variëert in één van de vier eigenschappen. 

Van de gebruikte metalen is het volgende bekend:

| Materiaal | kleur | $\rho$ in $\text{kg/m}^3$ | $C$ in $\text{J} / \text{(kg K)}$ | $\epsilon$ |
| --------- | ----- | --------- | ------------------ | ---|
| messing   | gelig | 8.73E3    | 3.8E2 | 0.6 |
| aluminium | witgrijs | 2.7E3     | 8.8E2 |  0.2 |
| staal     | grijs | 7.9E3     | 4.7E2 |  0.8 |

```{exercise} constanten
:label: ex-buis-5
Wat is het oppervlak van de buis (de cilinderwand plus de oppervlakken van de twee gaten)?
Wat is de waarde van de warmtecapaciteit in J/K van de drie buizen die je gekozen hebt?
```

```{solution} ex-buis-5

```

Plaats de eerste buis met de as verticaal in de grijparm met isolatieschoentjes. Positioneer de grijparm op een goede hoogte, zodat de thermometer op tafel kan liggen zonder dat de kabel van het thermokoppel strak staat. Plak het balletje van het thermokoppel vast aan de onderkant van de buis. Doe dit met geleidende tape en klem die vervolgens vast met een knijper. Meet nu de omgevingstemperatuur van de buis. 

```{note} 
Pas op het metalen mondstuk van de föhn. Je kan je hier gemakkelijk aan branden!
```

Voer vervolgens de volgende stappen uit:

1. Verhit de buis door hier met de föhn op te blazen. Laat de buis een temperatuur tussen de 50 en 60 $^{\circ}$ C bereiken. 
2. Bepaal hoe de tempaeratuur afneemt als functie van de tijd door gedurende tien minuten de temperatuur van de buis te meten. 
3. Doe dit voor de buis met en zonder houten dekseltje. 
4. Herhaal deze twee metingen voor de drie buizen in de set.

Bereken nu voor de zes situaties de waarde van $h$. Deel je resultaten met de andere groepjes die tegelijkertijd hebben gemeten. Vergelijk de resultaten van alle buizen. Kan je op basis van fysische en experimentele argumenten beredeneren wat de bijdrage is van de geleiding, convectie en straling op de waarde van $h$ en hoe deze verandert als functie van diameter, lengte en dikte? 

```{note}
De conclusie over de bijdrage van de verschillende termen aan $h$ is heel onzeker. Over de trend kan je dus dus ook niet veel meer dan steigend of dalend.
```

**Onzekerheidsbepaling**  



**Onafhankelijke variable:**  
Kijk naar de drie buizen en bepaal wat voor deze serie de onafhankelijke variabele is.

**Afhankelijke variable:**  
De afhankelijke waarde die je bepaalt bij elke meting is $h$ zoals gedefinieerd in de formules hierboven.

**Gecontroleerde variablen:**  
Bepaal welke variabelen voor jouw serie gecontroleerd zijn.


**Setup (tekening of foto):**  



**Notities:**  





## Resultaten

**Metingen**

```python
# Measurements: Explain the names of variables provide only raw data in np.arrays!
#Raw measurements 

times = np.arange(0,601,30)
one_open_temps = np.array([53.6, 52.4, 50.9, 49.1, 47.6, 46.1, 44.7, 43.3, 42.0, 40.9, 39.9, 38.9, 37.9, 37.2, 36.4, 35.7, 34.9, 34.3, 33.7, 33.2, 32.6])
one_close_temps = np.array([54.7, 53.1, 51.6, 50.2, 49.0, 47.7, 46.7, 45.7, 44.7, 43.8, 42.9, 41.8, 41.1, 40.4, 39.7, 39.0, 38.3, 37.7, 37.0, 36.5, 35.9])
two_open_temps = np.array([51.9, 48.9, 46.3, 43.8, 41.7, 40.0, 38.2, 37.0, 35.6, 34.4, 33.4, 32.4, 31.6, 30.7, 30.2, 29.4, 28.9, 28.4, 27.9, 27.6, 27.2])
two_close_temps = np.array([57.2, 55.4, 52.0, 50.1, 48.0, 46.5, 44.7, 43.0, 41.6, 40.2, 39.0, 37.8, 37.0, 35.8, 35.0, 34.2, 33.5, 32.9, 32.3, 31.6,31.1])
three_open_temps = np.array([57.4, 54.5, 51.5, 48.4, 45.9, 43.5, 41.3, 39.4, 37.5, 36.1, 34.9, 33.7, 32.6, 31.8, 31.0, 30.2, 29.5, 28.8, 28.3, 27.8, 27.4])
three_close_temps = np.array([55.0, 50.0, 46.9, 44.6, 42.1, 40.1, 38.3, 37.1, 35.4, 34.3, 33.0, 32.0, 31.1, 30.2, 29.6, 29.1, 28.4, 28.0, 27.5, 27.0, 26.5])

T0 = 22.7

plt.figure()
plt.plot(times,one_open_temps,'k.', label='one-open')
plt.plot(times,one_close_temps,'b.',label='one-close')
plt.xlabel('$t$ (s)')
plt.ylabel('$T$ (C)')
plt.legend()

plt.figure()
plt.plot(times,two_open_temps,'r.', label='two-open')
plt.plot(times,two_close_temps,'g.',label='two-close')
plt.xlabel('$t$ (s)')
plt.ylabel('$T$ (C)')
plt.legend()

plt.figure()
plt.plot(times,three_open_temps,'b.', label='three-open')
plt.plot(times,three_close_temps,'y.',label='three-close')
plt.xlabel('$t$ (s)')
plt.ylabel('$T$ (C)')
plt.legend()
plt.show()

buitenoppervlak1 = 2*np.pi*(2.525e-2+2.255e-2)*(10.21e-2+2.525e-2-2.255e-2)
buitenoppervlak2 = 2*np.pi*(1.515e-2+1.345e-2)*(1.515e-2+9.96e-2-1.345e-2)
buitenoppervlak3 = 2*np.pi*(0.5e-2+0.34e-2)*(0.5e-2+10.15e-2-0.34e-2)
C_one =3.8e2*8.73e3*(np.pi*((2.525e-2)**2-(2.255e-2)**2)*10.21e-2)
C_two =3.8e2*8.73e3*(np.pi*((1.515e-2)**2-(1.345e-2)**2)*9.96e-2)
C_three =3.8e2*8.73e3*(np.pi*((0.5e-2)**2-(0.34e-2)**2)*10.15e-2)




```

```python
def model(t,Tstart,tau):
    return T0+(Tstart-T0)*np.exp(-t/tau)

popt, pcov = curve_fit(model,times,one_open_temps,p0=[one_open_temps[0],300])
print('tau_one_open = ',popt[1], '+/-', np.sqrt(pcov[1,1]))

popt2, pcov2 = curve_fit(model,times,one_close_temps,p0=[one_close_temps[0],300])
print('tau_one_close = ',popt2[1], '+/-', np.sqrt(pcov2[1,1]))

popt3, pcov3 = curve_fit(model,times,two_open_temps,p0=[two_open_temps[0],300])
print('tau_two_open = ',popt3[1], '+/-', np.sqrt(pcov3[1,1]))

popt4, pcov4 = curve_fit(model,times,two_close_temps,p0=[two_close_temps[0],300])
print('tau_two_close = ',popt4[1], '+/-', np.sqrt(pcov4[1,1]))

popt5, pcov5 = curve_fit(model,times,three_open_temps,p0=[three_open_temps[0],300])
print('tau_three_open = ',popt5[1], '+/-', np.sqrt(pcov5[1,1]))

popt6, pcov6 = curve_fit(model,times,three_close_temps,p0=[three_close_temps[0],300])
print('tau_three_close = ',popt6[1], '+/-', np.sqrt(pcov6[1,1]))

```

```python
h_one_open = C_one/(popt[1]*buitenoppervlak1)
print('h_one_open ={:.2f}'.format(h_one_open))

h_one_close = C_one/(popt2[1]*buitenoppervlak1)
print('h_one_close = {:.2f}'.format(h_one_close))

h_two_open = C_two/(popt3[1]*buitenoppervlak2)
print('h_two_open ={:.2f}'.format(h_two_open))

h_two_close = C_two/(popt4[1]*buitenoppervlak2)
print('h_two_close ={:.2f}'.format(h_two_close))

h_three_open = C_three/(popt5[1]*buitenoppervlak3)
print('h_three_open ={:.2f}'.format(h_three_open))

h_three_close = C_three/(popt6[1]*buitenoppervlak3)
print('h_three_close ={:.2f}'.format(h_three_close))

```

```python
ttest = np.linspace(0,601,10000)
plt.figure()
plt.plot(times,one_open_temps,'k.', label='one-open')
plt.plot(ttest,model(ttest,*popt),'r--', label ='openfit')
plt.xlabel('$t$ (s)')
plt.ylabel('$T$ (C)')
plt.plot(times,one_close_temps,'b.',label='one-close')
plt.plot(ttest,model(ttest,*popt2),'r--', label ='closefit')
plt.legend()
plt.show()

plt.figure()
plt.plot(times,two_open_temps,'g.', label='two-open')
plt.plot(ttest,model(ttest,*popt3),'r--', label ='openfit')
plt.xlabel('$t$ (s)')
plt.ylabel('$T$ (C)')
plt.plot(times,two_close_temps,'r.',label='two-close')
plt.plot(ttest,model(ttest,*popt4),'r--', label ='closefit')
plt.legend()
plt.show()

plt.figure()
plt.plot(times,three_open_temps,'k.', label='three-open')
plt.plot(ttest,model(ttest,*popt5),'r--', label ='openfit')
plt.xlabel('$t$ (s)')
plt.ylabel('$T$ (C)')
plt.plot(times,three_close_temps,'b.',label='three-close')
plt.plot(ttest,model(ttest,*popt6),'r--', label ='closefit')
plt.legend()
plt.show()
```

**Notities:**  


**Discussie**





<!-- #region jupyter={"outputs_hidden": true} -->
Volgens onze uitkomsten volgen de zes metingen de goede exponentiele functie, dus de afkoelingswet van Newton met een constante h beschrijft de meting goed. onze waarden van h liggen tussen 6.5 en 9.5 $W/m^2K$ bij de dikkere buizen (1 en 2) koelt de buis met deksel duidelijk langzamer af. Dit komt waarschijnlijk omdat de deksele rvoor zorgt dat er minder luchtstroom is door de buis. bij de dunste buis is het verschil tussen degene met deksel en degene zonder niet zo groot, waarschijnlijk komt dit doordat de buis smaller is en minder luchtstroom heeft. De onzekerheid in tau uit de fit is klein dus dat is fijn. Echter kan de curve fit niet de onzekerheid uit de metingen meenemen, dus die zijn niet verwerkt in de onderheid in tau volgens de fit. Deze dragen natuurlijk wel bij aan de uiteindelijke zekerheid in C en tau, en dus ook h. Voor de volgende keer kunnen we beter de metingen herhalen om de onzekerheid te verkleinen en een nauwkeuriger waarde voor h te berekenen. Daarbij verschilden zowel de diameter als de wanddikte bij de buizen, dus voor de volgende keer moeten we buizen gebruiken die maar in 1 aspect verschillen. 
<!-- #endregion -->

## Conclusie



## Andere notities, opmerkingen, verklaringen, ideeen etc





Klaar? Lever de markdown file in.

```python

```
