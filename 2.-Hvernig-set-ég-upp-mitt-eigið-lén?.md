## Hvernig set ég upp mitt eigið lén?
Það getur verið mjög þægilegt að nota lén í staðinn fyrir hreina IP tölu. Það er líka nauðsynlegt að hafa lén fyrir HTTPS. Fyrsta skrefið er að benda léninu á ip töluna. Það er til nóg af upplýsingum á netinu til að gera þetta. DigitalOcean bíður líka upp á DNS þjónustu ókeypis með vefþjóninum. Aðalvandinn kemur þegar þú reynir að tengjast við síðuna.
Þá færðu örugglega upp eitthvað svona:
![502 villa](https://i.imgur.com/4f57dIT.png)

Til þess að laga þetta þarftu að stilla lénið þitt sem `allowed_host`. Þetta er gert inni í `settings.py` skránni. Til að gera þetta þarftu fyrst að kommenta út neðstu línuna:
     
    #ALLOWED_HOSTS = ip_addresses()

Í staðin seturu inn þessa línu:

    ALLOWED_HOSTS = [".þittlén.is", ".annaðlén.is"]

Taktu eftir því punktinum fyrir framana nafnið á léninu. Þetta gerir það að verkum að þú getur notað hvaða prefix sem er á undan léninu eins og til dæmis `www.þittlén.is` Þetta er allt inni í array svo þú getur látið eins mikið af lénum inn og þú villt. Ef þú villt geta tengst vefsíðunni með ip tölunni þá seturu bara `ALLOWED_HOSTS += ip_addresses()` í staðinn fyrir að kommenta út línuna.
