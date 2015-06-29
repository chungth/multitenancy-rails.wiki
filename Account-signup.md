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

Tạo account model 
 ```
rails g model account name:string
```
Chạy migration

 ```
rake db:migrate 
```

Tạo route cho action create 
```
post "/accounts", :to => "accounts#create", :as => :accounts
```
action create 

```
    def create
      account = Subscribem::Account.create(account_params)
      flash[:success] = "Your account has been successfully created."
      redirect_to subscribem.root_url
    end
```
 Params trong Rails 4 không tự động được accept nên cần permit:

```
    private
      def account_params
        params.require(:account).permit(:name)
      end
```
Add flash show up vào layouts cho engine:
```
<% flash.each do |k,v| %>
    <div class='flash <%= k %>'><%= v %></div>
<% end %>
```