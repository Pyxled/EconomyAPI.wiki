## Economy API

# How to define your own currency.
Defining your own currency is very simple and very easy with this API all you have to do is make your class you want to make your custom currency in _implements Currency_. Here is an example below.

    public class CurrencyClass implements Currency {
        @Override
        public String getName() {
            // Your currency name
            return null;
        }

        @Override
        public String currencyNamePlural() {
            // Your currency name plural
            return null;
        }

        @Override
        public String currencyNameSingular() {
            // Your currency name singular
            return null;
        }

        @Override
        public Economy.EconomyResponse withdraw(OfflinePlayer offlinePlayer, double amount) {
            // Withdraw amount from offlinePlayer return EconomyResponse for whether it failed or was successful
            return null;
        }

        @Override
        public Economy.EconomyResponse deposit(OfflinePlayer offlinePlayer, double amount) {
            // Deposit amount to offlinePlayer return EconomyResponse for whether it failed or was successful
            return null;
        }

        @Override
        public void setBalance(OfflinePlayer offlinePlayer, double amount) {
            // Set balance of offlinePlayer to amount
        }

        @Override
        public double getBalance(OfflinePlayer offlinePlayer) {
            // Return the balance of offlinePlayer
            return 0;
        }

        @Override
        public void resetBalance(OfflinePlayer offlinePlayer) {
            // Reset the balance of offlinePlayer
        }

        @Override
        public boolean hasAmount(OfflinePlayer offlinePlayer, double amount) {
            // Check if offlinePlayer has amount
            return false;
        }

        @Override
        public boolean hasPlayerAccount(OfflinePlayer offlinePlayer) {
            // Returns true or false
            return false;
        }

        @Override
        public void createPlayerAccount(OfflinePlayer offlinePlayer) {
            // Create the currency account in a file or another method of storage for offlinePlayer
        }
    }

# How to register your own currency.
Registering your currency to the API is quite simple. Here is an example below.

    EconomyRegistrar.useCurrency(<Your class that implements currency>);

# How to access currency functions.
You may want to access currency functions when you are depositing/withdrawing or even resetting a players balance. Here is an example of what this looks like below. Please note EconomyRegistrar.getCurrency(); throws a CurrencyNotFoundException if no currency has been found.

    Currency currency = EconomyRegistrar.getCurrency();
    
    public void resetBalanceFor(OfflinePlayer offlinePlayer){
       currency.resetBalance(offlinePlayer);
    }
