## Economy API

# How to define your own currency.
Defining your own currency is very simple and very easy with this API all you have to do is make your class you want to make your custom currency in _implements Currency_. Here is an example below.

    public class CurrencyClass implements Currency {
        @Override
        public String getName() {
            return null;
        }
    
        @Override
        public String currencyNamePlural() {
            return null;
        }
    
        @Override
        public String currencyNameSingular() {
            return null;
        }
    
        @Override
        public Economy.EconomyResponse withdraw(OfflinePlayer offlinePlayer, double amount) {
            return null;
        }
    
        @Override
        public Economy.EconomyResponse deposit(OfflinePlayer offlinePlayer, double amount) {
            return null;
        }
    
        @Override
        public void setBalance(OfflinePlayer offlinePlayer, double amount) {
    
        }
    
        @Override
        public double getBalance(OfflinePlayer offlinePlayer) {
            return 0;
        }
    
        @Override
        public void resetBalance(OfflinePlayer offlinePlayer) {
    
        }
    
        @Override
        public boolean hasAmount(OfflinePlayer offlinePlayer, double amount) {
            return false;
        }
    
        @Override
        public boolean hasPlayerAccount(OfflinePlayer offlinePlayer) {
            return false;
        }
    
        @Override
        public void createPlayerAccount(OfflinePlayer offlinePlayer) {
    
        }
    }

# How to register your own currency.
Registering your currency to the API is quite simple. Here is an example below.

    EconomyRegistrar.userCurrency(<Your class that implements currency>);

# How to access currency functions.
You may want to access currency functions when you are depositing/withdrawing or even resetting a players balance. Here is an example of what this looks like below.

    Currency currency = EconomyRegistrar.getCurrency();
    
    public void resetBalanceFor(OfflinePlayer offlinePlayer){
       currency.resetBalance(offlinePlayer);
    }
