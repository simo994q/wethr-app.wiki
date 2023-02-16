# State One

### initApp()
initApp() skal calles når windowet er loadet. Når initApp() calles skal funktionen køre disse funktioner:
### fetchData()
fetchData() skal hente data fra API'en og lagre dataen i en variabel. Den skal også gå videre til State Two når dataen er hentet og tjekket om det er korrekt
### loadingScreen()
loadingScreen() skal bygge loading-viewet
### myApp
initApp() skal også hente HTML-elementet "myApp" som container


# State Two

### buildDailyView()
buildDailyView() skal bygge daily-view viewet
### buildNavBar()
buildNavBar() skal bygge navigations-baren
### fillDailyData()
fillDailyData() skal fylde den passende data ind på de pladser, der skal vise noget data
### swipeFunction()
swipeFunction() skal lytte efter swipe-inputs. Dataen skal ændre sig afhængig af hvilken tidspunkt på dagen man ser, når man swiper fra højre og venstre. Når brugeren swiper 48 timer frem eller tilbage, kan brugeren ikke swipe længere.


# State Three

### buildFiveDayView()
buildFiveDayView() skal bygge 5-dages-prognose viewet
### buildDetailView()
buildDetailView() skal bygge de detaljerede lister med data over de specifikke dage. De skal ikke kunne ses umiddelbart, kun når brugeren trykker på dropdown knappen.
### buildNavBar()
buildNavBar() skal bygge navigations-baren igen
### fillFiveDayData()
fillFiveDayData() skal indsætte data de korrekte steder på 5-dags-prognosen, og på de detaljerede dropdown lister
### dropdownFunction()
dropdownFunction() skal vise den dropdown-liste der tilhører den dag man vælger dropdown-listen fra







