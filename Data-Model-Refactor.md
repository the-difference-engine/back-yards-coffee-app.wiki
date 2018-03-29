### My Recommendations
  - Change carted_products table (or just delete and create new table if that is easier)
    - change table name to carts
    - remove product_id, quantity, grind_id, sku, name, price
    - add order_id field
    - has_one :order in model
    - has_many :line_items
    - has_many :products, through: line_items

  - Create line_items table (the alternative of which is has_and_belongs_to_many between carts and products, I prefer a new table)
    - fields:
      - cart_id
      - product_id
      - quantity
    - belongs_to :cart

  - Change products table
    - add type field (subscription or one-time-buy)
    - add interval field
    - basically make one item for every combination of subscription type and product name (not the best data modeling, but it is quick and dirty)
    - example field:
      - name: 'Blend of Blends'
      - description: 'whatever'
      - type: 'subscription'
      - interval: 'weekly'

### How we could manage future orders (aka subscriptions)
  - A new table called future_orders, with a field called fulfilled and another called due_date
  - Upon PAYMENT of an order with a subscription line items, we have an after_save hook that will spawn a certain number of records based on the interval of the subscription. For a monthly sub, we would spawn 11 records (12 records initially, but only 11 future orders), a weekly sub, 51 records, etc... There would be a field on this record called fufilled. Imagine a button that the admin presses once they charge the card in stripe.
  - This is the tough one to figure out

### Next Steps
  - Once we do this, pretty much everything will break on the site
  - Once we finish this the code will be immaculate though, easy to extend and such
  - To avoid conflicts, perhaps two of you should pair to get these migrations out of the way and merged.
  - Once merged, divide and conquer. One person take one view and someone else another
