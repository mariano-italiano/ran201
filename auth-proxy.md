## 1. Logowanie do Ranchera (jako user1)
  - logowanie przy użyciu konta lokalnego lub SSO
  - weryfikacja usera (user1)
  - utworzenie sesji w Rancherze
## 2. Wysłanie żądania
  - klikamy 'utwórz namespace' na klaster1
  - http request do Ranchera (przez przeglądarkę)
  - Rancher rozpoznaje dany request (od usera1 na klater1 --> utwórz nowy ns)
## 3. Authentication Proxy
  - sprawdzanie kim jest user (identyfikacja na podstawie sesji)
  - sprawdzanie RBACa (czy user1 ma prawo tworzyć nowy ns na klaster1)
  - jeśli prawa są ok - request jest "proxowany" przez Auth Proxy do downstream cluster klaster1
  - jeśli brak uprawnień - request denied - zwracany kod błędu 
## 4. Połączenie z downstream klaster1
  - nawiązanie połączenia przez cluster agenta
  - authentication proxy wysyła żądanie przez WebSocket (który otworzył cluster-agent wcześniej)
  - przekazanie komendy do kube-apiservera downstream klaster1 i pobranie response code
## 5. Odpowiedź do user1
  - authentication proxy odbiera odpowiedź (response code)
  - wysłanie kodu odp. do użytkownika (do przeglądarki) w Rancherze
