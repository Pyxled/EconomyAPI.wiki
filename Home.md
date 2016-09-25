## Economy API

# How to define your own currency.
Registering your currency to the API is quite simple here is an example below.
    EconomyRegistrar.userCurrency(<Your class that implements currency>);
This registers your currency to the API.

# How to access currency functions.
You may want to access currency functions when you are depositing/withdrawing or even resetting a players balance. Here is an example of what this looks like below.
    Currency currency = EconomyRegistrar.getCurrency();
    
    public void resetBalanceFor(OfflinePlayer offlinePlayer){
       currency.resetBalance(offlinePlayer);
    }
