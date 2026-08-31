* Nordnet docs: https://www.nordnet.no/externalapi/docs/getting_started
* Apple Health (HealthKit): https://developer.apple.com/documentation/healthkit
* Værdata (YR for developers): https://developer.yr.no/doc/
* Bokdata (Hardcover.app): https://docs.hardcover.app/api/getting-started/#api-response-codes
* Oda MCP(!!)
  *   Handlekurv
  - get_cart – se innholdet i kurven (inkl. lenke til kassen)
  - manipulate_cart – legge til, endre antall eller fjerne varer
  - clear_cart – tømme kurven

  Produkter og anbefalinger
  - product_search – søke etter varer
  - get_brand / get_category – utforske merkevarer og kategorier
  - similar_and_related_products – finne lignende/relaterte varer
  - likely_to_buy – varer du sannsynligvis skal kjøpe (basert på historikk)
  - unique_for_you – personlige anbefalinger

  Oppskrifter og middag
  - recipe_search – søke i oppskrifter
  - get_dinner_lists – middagslister
  - get_liked_recipes / get_purchased_recipes – oppskrifter du har likt eller handlet

  Handlelister
  - get_product_lists / get_product_list – se listene dine
  - create_product_list / manipulate_product_list / delete_product_list – opprette, endre og slette lister

  Bestillinger og levering
  - get_orders / get_order – ordrehistorikk og detaljer
  - order_tracking – spore aktiv levering
  - get_delivery_addresses – leveringsadressene dine
  - get_delivery_slots / select_delivery_slot – se og velge leveringstidspunkt

  Annet
  - feedback – sende forbedringsforslag til MCP-teamet hos Oda

  Merk: selve betalingen/utsjekken skjer ikke her – jeg kan fylle kurven og velge leveringstid, og så gir jeg deg en
  lenke til kassen når du er klar. Typisk bruk: «lag en handleliste for taco til 4», «legg forrige ukes faste varer i
  kurven», eller «finn en leveringstid tirsdag kveld».