# Test case:
  `spec/features/accounts/sign_up_spec.rb`

```
require "rails_helper"
feature "Accounts" do
  scenario "creating an account" do
    visit subscribem.root_path
    click_link "Account Sign Up"
    fill_in "Name", :with => "Test"
    click_button "Create Account"
    success_message = "Your account has been successfully created."
    expect(page).to have_content(success_message)
    end
end
``` 
# Tạo Dashboard controller

Config root in  `config/routes.rb`

```
Subscribem::Engine.routes.draw do
  root "dashboard#index"
end 
```
Generate:
```
rails g controller dashboard
```
Tạo view file `app/views/subscribem/dashboard/index.html.erb` nội dung: 
```
<%= link_to "Account Sign Up", sign_up_path %>
```
# Tạo account controller 
```
rails g controller accounts
```
config/routes.rb  
```
get "/sign_up", :to => "accounts#new", :as => :sign_up
```
Tạo view cho  `new` action: `app/views/subscribem/accounts/new.html.erb`
```
<h2>Sign Up</h2>
<%= form_for(@account) do |account| %>
<p>
<%= account.label :name %><br>
<%= account.text_field :name %>
</p>
<%= account.submit %>
<% end %>

```

 `new` action:
```
def new
@account = Subscribem::Account.new
end
```
 