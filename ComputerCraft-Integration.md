> [!CAUTION] <h1>
> **This is a 1.0.7 feature**
> and currently is not in any public release

The following peripherals become available to [CC:Tweaked](https://tweaked.cc/) when Numismatics is installed:

* [Brass Depositor](#brass-depositor-and-vendor)
* [Vendor](#brass-depositor-and-vendor)
* [Bank Terminal](#bank-terminal)

___


## Brass Depositor and Vendor
| Method                                                                                   | Description                                          |
|------------------------------------------------------------------------------------------|------------------------------------------------------|
| [`setCoinAmount(String coinName, int amount)`](#setcoinamountstring-coinname-int-amount) | Sets the price with the coinName provided and amount |
| [`setTotalPrice(int spurAmount)`](#settotalpriceint-spuramount)                          | Sets the total price                                 |
| [`getTotalPrice()`](#getTotalPrice)                                                      | Get the total price                                  |
| [`getPrice(String coinName)`](#getpricestring-coinname)                                  | Get the price with the coinName provided             |

---
### `setCoinAmount(String coinName, int amount)`
Set's the price for the attached block, you can control what amount is set for each coin by using the coin names.

### `setTotalPrice(int spurAmount)`
Set's the total price for the attached block in spurs.

### `getTotalPrice()`
Get the total price of the attached block in spurs.

**Returns**
- `number` The total price in spurs

### `getPrice(String coinName)`
Get the price of the attached block in the coinName provided.

**Returns**
- `number` The total price in the provided coinName

---

<br/>

## Bank Terminal
| Method                                                                                                                                                                             | Description                                                                       |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [`getBalance(String accountID)`](#getbalancestring-accountid)                                                                                                                      | Gets the balance (in spurs) of the specified account                              |
| [`getMaxAvailableWithdrawal(String accountID, String authorizationID)`](#getmaxavailablewithdrawalstring-accountid-string-authorizationid)                                         | Gets the maximum number of spurs that can be withdrawn from the specified account |
| [`transfer(String fromAccountID, String fromAuthorizationID, String toAccountID, int amount)`](#transferstringfromaccountid-stringfromauthorizationid-stringtoaccountid-intamount) | Transfer `amount` spurs between the specified accounts                            |

---
## `getAccounts()`
Gets a list of UUIDs for all accounts.
#### **Returns**
 - `list` of UUIDs for all accounts.

## `getAccountLabel(String accountID)`
Get the label of the specified account.

Throws an error if the account is not found.
#### **Returns**
- `string` the name of the specified account.

## `isPlayerOwned(String accountID)`
Whether a player owns the specified account or not.
#### **Returns**
 - `bool` true if account is player-owned, false if not.

### `getBalance(String accountID)`
Get the balance of the specified account.

Throws an error if the account is not found.
#### **Returns**
- `number` The balance of the account in spurs

## `getSubAccounts(String accountID)`
Gives a list of UUIDs for any sub-accounts inside of specified account.
Only displays sub-accounts with authorisation type set to `Anybody`.
#### **Returns**
- `list` of UUIDs for sub-accounts

### `getSubAccountLabel(String accountID, String authorizationID)`
Returns the name for the specified sub-account inside of the specified account.
Authorisation type must be set to `Anybody` otherwise will throw an error.
#### **Returns**
- `string` the name of the specified sub-account.

### `getMaxAvailableWithdrawal(String accountID, String authorizationID)`
Get the maximum number of spurs that can be withdrawn from the specified account. The Sub Account specified by `authorizationID` must be set to Authorization Type `Anybody`, otherwise the amount will be 0.

Throws an error if the account is not found

**Returns**
- `number` The maximum number of spurs that can be withdrawn from the account (the minimum of the account balance and remaining spend limit, if applicable)

### `transfer(String fromAccountID, String fromAuthorizationID, String toAccountID, int amount)`
Transfer `amount` spurs between the specified accounts. The Sub Account specified by `fromAuthorizationID` must be set to Authorization Type `Anybody`.

Throws an error if accounts are not found, if the Sub Account isn't authorized, or if there is insufficient balance.