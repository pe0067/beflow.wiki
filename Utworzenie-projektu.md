Aby rozpocząć pracę nad projektem w BeFlow, wykonujemy następujące kroki:

* Utworzenie katalogu projektu: Na początek tworzymy nowy katalog, który będzie służył jako nasz projekt. W tym katalogu będziemy przechowywać wszystkie pliki związane z projektem.
* Dodanie pliku modelu IFC: Wklejamy do katalogu plik modelu w formacie IFC (Industry Foundation Classes). Plik ten zawiera informacje o geometrii, materiałach, relacjach między elementami oraz innymi aspektami projektu. Może to być model architektoniczny, konstrukcyjny lub instalacyjny.
* Otwarcie Bim Vision z pluginem BeFlow: Bim Vision to narzędzie do przeglądania modeli BIM. Po zainstalowaniu pluginu BeFlow, możemy korzystać z dodatkowych funkcji, takich jak analiza, wizualizacja i zarządzanie danymi.
* Tworzenie nowego projektu w zakładce Polbase: W Bim Vision otwieramy zakładkę Polbase i wybieramy opcję “Create new project”. To pozwoli nam stworzyć nowy projekt, który będzie powiązany z naszym wcześniej utworzonym katalogiem. W ramach projektu będziemy pracować nad analizą, wizualizacją i koordynacją modelu.
![image](https://github.com/pe0067/beflow/assets/86341947/a129bf09-ed4d-42c2-a8a6-49323c9b9a88)
* Teraz powinno pojawić się okno wstępnej konfiguracji. Wpisujemy tu hasło którym zabezpieczymy plik przed przypadkową edycją. Ustawimy liczbę backupów oraz wybierzemy wg. potrzeb funkcje tworzenia backupu:
	- Content backup: oznacza że tworzona będzie kopia całego zestawu zależności oraz modelu ifc.
	- Daily backup: oznacza tworzenie kopii przy pierwszym uruchomieniu każdego dnia.
