While the CLI will produce `standard` PDF reports, I also wanted to provide quick HTML versions.

VFWCash is much like the Rails Thor application, it provides a CLI to do many things. Some of those thing do things like start the server.

### How things work

#### CLI
* Thor basically starts the CLI and parses the ARGV and responds to the commands.
* The CLI instantiates a new Controller and calls the command action in the controller
  * The controllers main job to start the sqlite3 database in a new ActiveRecord::Base, then respond to the command that produces the report
  * The controller also instantiates a Gcash class that sets up the interface to GnuCash table
* There are some common `helper` methods and constants in in vfwcash.rb. The constants include loading the users config.yml file.

#### Pseudo API

The API adds another version of the controller to responds to Ruby calls. It also loads the DB and responds to commands, but does not display the PDF, it just returns the Prawn PDF class.

Since the Gcash instantiation is an API attribute, you can call methods in the Gcash class to produce raw data (hashes).  This includes balances and transactions based on the report

For instance, to get the data needed for a split_register, you'd do something like this from irb:

    require 'vfwcash'
    api = Vfwcash::Api.new(date) # <=  @cash & @config
    @cash = api.cash
    @cash.get_fund_balances(from,to) @ <= gets and sets balances between two dates (usually month)
    @response = @cash.split_register_api(date) # <= and array of transactions to produce the register.

Note that dates are created in-between the lines!
