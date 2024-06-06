> [!CAUTION] <h1>
> **This is a 1.0.7 feature**
> and currently is not in any public release

The following peripherals become available to [CC:Tweaked](https://tweaked.cc/) when Numismatics is installed:

* [Brass Depositor](#brass-depositor-and-vendor)
* [Vendor](#brass-depositor-and-vendor)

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