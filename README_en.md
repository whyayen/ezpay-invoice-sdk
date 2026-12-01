# Ezpay Invoice SDK (Unofficial)
[![Gem Version](https://badge.fury.io/rb/ezpay-invoice.svg)](http://badge.fury.io/rb/ezpay-invoice)

[繁體中文](README.md) | English

Ruby SDK for Ezpay Invoice.

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
  - [Configuration](#configuration)
    - [Global](#global)
    - [Individual](#individual)
  - [Must Know](#must-know)
  - [Invoice Issue](#invoice-issue)
  - [Invoice Touch Issue](#invoice-touch-issue)
  - [Invoice Invalid](#invoice-invalid)
  - [Allowance Issue](#allowance-issue)
  - [Allowance Touch Issue](#allowance-touch-issue)
  - [Allowance Invalid](#allowance-invalid)
  - [Invoice Search](#invoice-search)
  - [Ezpay Error](#ezpay-error)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)


## Installation

Ezpay Invoice SDK 0.1.0 requires Ruby 3.2 or later and Active Support 8.0.5.2 or later. If you use Rails, your application must use a Rails version that meets this Active Support requirement.

Add this line to your application's Gemfile:

```ruby
gem 'ezpay-invoice'
```

And then execute:

    $ bundle install

Or install it yourself as:

    $ gem install ezpay-invoice

Access the library in Ruby:
```ruby
require 'ezpay-invoice'
```

## Usage

### Configuration
You need to configure your merchant settings before use.
| Field | Type | Purpose | Default | Required |
| :--- | :--- | :--- | :--- | :---: |
| merchant_id | String | Merchant ID | nil | ✔️ |
| hash_key | String | API Hash Key | nil | ✔️ |
| hash_iv | String | API Hash IV | nil | ✔️ |
| mode | String | Test or production environment | dev |  |

Note: the default environment is the **test environment**. **To issue real invoices in the production environment**, set `mode` to `prod`.

Ezpay dashboards
- [Test environment](https://cinv.ezpay.com.tw/)
- [Production environment](https://inv.ezpay.com.tw/)

This SDK currently implements only invoice issue, invoice invalid, allowance issue, allowance invalid, and invoice search. Invoice track (字軌) features are not supported.

For details, see the Ezpay e-invoice API integration manual:
https://inv.ezpay.com.tw/dw_files/info_api/EZP_INVI_1_2_1.pdf

#### Global
Use `EzpayInvoice.setup` to configure your merchant settings. Subsequent operations use the settings in `EzpayInvoice.config` by default.

```ruby
EzpayInvoice.setup do |config|
  config.merchant_id = 'your_merchant_id'
  config.hash_key = 'your_hash_key'
  config.hash_iv = 'your_hash_iv'
  config.mode = 'dev' # or prod, default value is dev
end
```

Rails users can create a `config/initializers/ezpay_invoice.rb` file and configure it there:
```ruby
EzpayInvoice.setup do |config|
  config.merchant_id = 'merchant_id_from_yml_or_credential'
  config.hash_key = 'your_hash_key_from_yml_or_credential'
  config.hash_iv = 'your_hash_iv_from_yml_or_credential'
  config.mode = Rails.env == 'production' ? 'prod' : 'dev'
end
```

#### Individual
If you need to issue invoices for several merchants separately, pass the merchant settings when creating each Client.

```ruby
store1 = EzpayInvoice::Client.new({
  merchant_id: 'your_merchant_id',
  hash_key: 'your_hash_key',
  hash_iv: 'your_hash_iv',
  mode: 'prod' # default value is dev
})

store2 = EzpayInvoice::Client.new({
  merchant_id: 'your_merchant_id2',
  hash_key: 'your_hash_key2',
  hash_iv: 'your_hash_iv2',
  mode: 'prod' # default value is dev
})

# store1.invoice_issue({...}) issues an invoice with the store1 Client
# store2.invoice_issue({...}) issues an invoice with the store2 Client
```

### Must Know
Field names are the same as in the manual, except that the naming case is unified to snake case. Item-related fields (`item_amt`, `item_name`, etc.) are Arrays; when the SDK calls the API, they are automatically converted to strings with each entry separated by `|`.

We recommend reading this alongside the [official manual](https://inv.ezpay.com.tw/dw_files/info_api/EZP_INVI_1_2_1.pdf). `RespondType`, `Version` and `TimeStamp` are filled in by default; all other fields are the same as in the manual, and the SDK does not fill in defaults for them.

Fields that are not defined are ignored. For example:
```ruby
client.invoice_issue({ a: 'x' })
```
Here the `a` field is not sent to the API. So if the API changes and fields are added or modified, the fields defined in this package must be updated.

In addition, `response.result` returns a `check_code` field, which is used to verify that the response was really sent by Ezpay. The SDK does not verify it for you, because some methods lack the fields needed for verification, so you need to verify it yourself. See Appendix 2 of the manual for the verification method.

### Invoice Issue
`invoice_issue` issues an e-invoice.

| Field | Type | Purpose | Default | Required |
| :--- | :--- | :--- | :--- | :---: |
| timestamp | Integer | Timestamp | Time.now.to_i | |
| trans_num | String | ezPay platform transaction number | nil |  |
| merchant_order_no | String | Custom order number | nil | ✔️ |
| status | String | How the invoice is issued | nil | ✔️ |
| create_status_time | Date | Scheduled issue date | nil |  |
| category | String | Invoice category | nil | ✔️ |
| buyer_name | String | Buyer name | nil | ✔️ |
| buyer_ubn | String | Buyer unified business number | nil |  |
| buyer_address | String | Buyer address | nil |  |
| buyer_email | String | Buyer email | nil |  |
| carrier_type | String | Carrier type | nil |  |
| carrier_num | String | Carrier number | nil |  |
| love_code | Integer | Donation code | nil |  |
| print_flag | String | Request a paper invoice | nil | ✔️ |
| kiosk_print_flag | String | Allow printing at partner convenience store kiosks | nil |  |
| tax_type | String | Tax type | nil | ✔️ |
| tax_rate | Float | Tax rate | nil | ✔️ |
| customs_clearance | String | Customs clearance flag | nil |  |
| amt | Integer | Total sales amount | nil | ✔️ |
| amt_sales | Integer | Sales amount (taxable) | nil |  |
| amt_zero | Integer | Sales amount (zero-rated) | nil |  |
| amt_free | Integer | Sales amount (tax-free) | nil |  |
| tax_amt | Integer | Tax amount | nil | ✔️ |
| total_amt | Integer | Invoice amount | nil | ✔️ |
| item_name | String Array | Item names | nil | ✔️ |
| item_count | Integer Array | Item quantities | nil | ✔️ |
| item_unit | String Array | Item units | nil | ✔️ |
| item_price | Integer Array | Item unit prices | nil | ✔️ |
| item_amt | Integer Array | Item subtotals | nil | ✔️ |
| item_tax_type | Integer Array | Item tax types | nil |  |
| comment | String | Remarks | nil |  |

Example
```ruby
client = EzpayInvoice::Client.new
payload = {
  merchant_order_no: 'G20220101012',
  status: '1',
  category: 'B2B',
  buyer_name: '好人好事代表公司',
  buyer_ubn: '11223344',
  buyer_email: 'your_buyer@email.com',
  print_flag: 'Y',
  tax_type: '1',
  tax_rate: 5,
  amt: 8000,
  tax_amt: 400,
  total_amt: 8400,
  item_name: ['廣告費', '商務車租賃'],
  item_count: [1, 2],
  item_unit: ['筆', '小時'],
  item_price: [5000, 1500],
  item_amt: [5000, 3000],
  item_tax_type: [1, 1]
}
response = client.invoice_issue(payload)
response.status # => "SUCCESS"
response.message # => "發票開立成功" (invoice issued successfully)
response.result
# =>  {"check_code"=>"ABCS***********3", "merchant_id"=>"3******2", "merchant_order_no"=>"G20220101013", "invoice_number"=>"ZH10000009", "total_amt"=>8400, "invoice_trans_no"=>"22011614342665747", "random_num"=>"8198", "create_time"=>"2022-01-16 14:34:26", "bar_code"=>"11102ZH100000098198", "q_rcode_l"=>"ZH100000091110116819800001f40000020d01122334461385956p+gqDeGDbLTQM4XuD4sEvQ==:**********:2:2:1:廣告費:1:5000:商務車租賃:2:1500", "q_rcode_r"=>"**"}
```

If Ezpay returns an error code during the process, the SDK raises `EzpayResponseError` directly. See [Ezpay Error](#ezpay-error) for how to handle it.

### Invoice Touch Issue
`invoice_touch_issue` immediately triggers invoices that are waiting to be issued or scheduled for automatic issue.

| Field | Type | Purpose | Default | Required |
| :--- | :--- | :--- | :--- | :---: |
| timestamp | Integer | Timestamp | Time.now.to_i | |
| trans_num | String | ezPay platform transaction number | nil |  |
| invoice_trans_no | String | ezPay e-invoice issue number | nil | ✔️ |
| merchant_order_no | String | Custom order number | nil | ✔️ |
| total_amt | Integer | Invoice amount | nil | ✔️ |

Example
```ruby
payload = {
  merchant_order_no: 'G20220101012',
  invoice_trans_no: '22011614342665747',
  total_amt: 8400
}
response = client.invoice_touch_issue(payload)
response.result
```

### Invoice Invalid
`invoice_invalid` voids an invoice.

| Field | Type | Purpose | Default | Required |
| :--- | :--- | :--- | :--- | :---: |
| timestamp | Integer | Timestamp | Time.now.to_i | |
| invoice_number | String | Invoice number | nil | ✔️ |
| invalid_reason | String | Reason for voiding | nil | ✔️ |


Example
```ruby
payload = {
  invoice_number: 'ZH10000008',
  invalid_reason: '退貨' # product return
}

response = client.invoice_invalid(payload)
response.result
```

### Allowance Issue
`allowance_issue` issues an allowance (a credit against an issued invoice).

| Field | Type | Purpose | Default | Required |
| :--- | :--- | :--- | :--- | :---: |
| timestamp | Integer | Timestamp | Time.now.to_i | |
| invoice_no | String | Invoice number | nil | ✔️ |
| merchant_order_no | String | Custom order number | nil | ✔️ |
| item_name | String Array | Allowance item names | nil | ✔️ |
| item_count | Integer Array | Allowance item quantities | nil | ✔️ |
| item_unit | String Array | Allowance item units | nil | ✔️ |
| item_price | Integer Array | Allowance item unit prices | nil | ✔️ |
| item_amt | Integer Array | Allowance item subtotals | nil | ✔️ |
| tax_type_for_mixed | Integer | Allowance tax type | nil |  |
| item_tax_amt | Integer Array | Allowance item tax amounts | nil | ✔️ |
| total_amt | Integer | Total allowance amount | nil | ✔️ |
| buyer_email | String | Buyer email | nil |  |
| status | String | How the allowance is confirmed | nil | ✔️ |

Example
```ruby
payload = {
  invoice_no: 'ZH10000010',
  merchant_order_no: 'G20220101014',
  buyer_email: 'junjun.st.tw01@gmail.com',
  item_name: ['廣告費', '商務車租賃'],
  item_count: [1, 2],
  item_unit: ['筆', '小時'],
  item_price: [3000, 1500],
  item_amt: [3000, 3000],
  item_tax_amt: [150, 150],
  tax_type_for_mixed: 1,
  total_amt: 6300,
  status: '1'
}

response = client.allowance_issue(payload)
response.result
```

### Allowance Touch Issue
`allowance_touch_issue` triggers confirming or cancelling an allowance.

| Field | Type | Purpose | Default | Required |
| :--- | :--- | :--- | :--- | :---: |
| timestamp | Integer | Timestamp | Time.now.to_i | |
| allowance_status | String | Allowance status to trigger | nil | ✔️ |
| allowance_no | String | Allowance number | nil | ✔️ |
| merchant_order_no | String | Custom order number | nil | ✔️ |
| total_amt | Integer | Total allowance amount | nil | ✔️ |

Example
```ruby
payload = {
  allowance_no: 'A220116015800106',
  allowance_status: 'D',
  merchant_order_no: 'G20220101014',
  total_amt: 6300,
}

response = client.allowance_touch_issue(payload)
response.result
```

### Allowance Invalid
`allowance_invalid` voids an allowance.

| Field | Type | Purpose | Default | Required |
| :--- | :--- | :--- | :--- | :---: |
| timestamp | Integer | Timestamp | Time.now.to_i | |
| allowance_no | String | Allowance number | nil | ✔️ |
| invalid_reason | String | Reason for voiding | nil | ✔️ |

Example
```ruby
payload = {
  allowance_no: 'A220116015800106',
  invalid_reason: '作廢折讓' # void the allowance
}

response = client.allowance_invalid(payload)
response.result
```

### Invoice Search
`invoice_search` looks up an invoice.

| Field | Type | Purpose | Default | Required |
| :--- | :--- | :--- | :--- | :---: |
| timestamp | Integer | Timestamp | Time.now.to_i | |
| search_type | String | Search method | nil |  |
| merchant_order_no | String | Order number | nil | ✔️ |
| total_amt | String | Invoice amount | nil | ✔️ |
| invoice_number | String | Invoice number | nil | ✔️ |
| random_num | String | Invoice anti-counterfeit random code | nil | ✔️ |
| display_flag | String | Whether to show the search result on the ezPay web page | nil | |

Example
```ruby
payload = {
  search_type: '0',
  merchant_order_no: 'G20220101014',
  invoice_number: 'ZH10000008',
  total_amt: '8400',
  random_num: '8856'
}

response = client.invoice_search(payload)
response.result
```

### Ezpay Error
When any of the methods above is called and the Ezpay API returns an error defined in the manual, such as:
| Error code | Reason |
| :---: | :---: |
| KEY10002 | Data decryption error |
| KEY10004 | Incomplete data |

For more error codes, see Appendix 9 of the [official manual](https://inv.ezpay.com.tw/dw_files/info_api/EZP_INVI_1_2_1.pdf).

When such an error is received, the SDK raises an `EzpayResponseError` and stores the `status` and `message` in the exception. To catch and handle specific errors, see the following pseudo code:

```ruby
begin
  client.invoice_issue(payload)
rescue EzpayInvoice::EzpayResponseError => e
  puts e.status
  puts e.message
  # handle the error
end
```

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update the version number in `version.rb`, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and tags, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/whyayen/ezpay-invoice-sdk.


## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
