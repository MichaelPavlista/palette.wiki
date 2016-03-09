#Palette
PHP rozšíření umožňující pokročilou manipulaci s obrázky a usnadňující tvoření miniatur a verzí obrázků.

##K čemu Palette slouží a jak funguje?
- Palette slouží k jednoduchému tvoření různých variant obrázku.
- Varianta daného obrázku je vždy generovaná při první požadavku na požadovanou variantu obrázku.
- Generování varianty obrázku se neprovádí při běhu spušťěného PHP scriptu, Palette pouze **vygeneruje url** adresu na které bude požadovaná varianta dostupná. Až při naštívění této url se tato varianta (pokud nebyla již vytvořena dříve) vygeneruje.   Díky tomuto principu vytváření variant obrázku není problém na jedné stránce generovat klidně 100+ variant bez toho, aby PHP došly prostředky, nebo načítání stránky trvalo delší dobu.

## Instalace a nastavení
1) Palette naistalujeme do projektu nejlépe pomocí composeru.

     php composer.phar require pavlista/palette

2) Vytvoříme instanci služby **Palette\Service**, která zajišťuje přístup k funkcím Palette.
Třída má pouze jeden povinný parametr a to instanci třídy, která implementuje interface Palette\Generator\IPictureGenerator v Palette je již připravená implementace a to třída **Palette\Generator\Server**.

Vytvoření instance Palette by mělo vypadat takto:

