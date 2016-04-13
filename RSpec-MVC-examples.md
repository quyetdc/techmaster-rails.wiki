
### Installation

1. Installation
```
  group :development, :test do
      gem 'rspec-rails'
  end
```

2. bundle install

3. generate rspec configures: ``` rails generate rspec:install ```

4. Run spec test by command: ```rspec spec``` or we can run each folder like this ```rspec spec/controllers``` or run each file: ```rspec spec/models/user_rspec.rb```

### References
* [Built in matchers](https://www.relishapp.com/rspec/rspec-expectations/docs/built-in-matchers)
* [Rails active record validation](http://guides.rubyonrails.org/active_record_validations.html)

### Model spec

```
# spec/models/user_spec.rb

require 'rails_helper'

RSpec.describe 'User', type: :model do

  let(:user) { User.create(name: 'test', age: 26) }

  it { expect(user).to be_valid }

  describe "invalid cases" do
    it 'no name' do
      user.name = nil
      expect(user).not_to be_valid
    end
  end
end
# app/models/user.rb
class User < ActiveRecord::Base
  validates :name, presence: true
end
```

### Controllers Spec

For controller tests below, we can try each test first, then running spec, and try to fix it by changing the controllers, routes, and making view files

```
require 'rails_helper'

# We have type model, controller, feature ...
RSpec.describe UsersController, type: :controller do
  before :each do
	# use / and will run for each describe / context / it statement below
  end
  before :all do
	# use for all describe / context / it statement below
	# will be run just 1 time
  end

  after :each do
  end
  after :all do
  end

  # use let to assign value variable which is used in below test cases
  let(:valid_attributes) { { name: 'valid user', age: 15, email: 'quyetdc.uet@gmail.com' } }

  let(:invalid_attributes) { { name: 'invalid user' } }

  describe "GET #index" do
    before :all do
      User.destroy_all
      @user = User.create(name: 'test user', age: 15, email: 'quyetdc.uet@gmail.com')
    end
    it "assigns all users to @users" do
      get :index, {}
      expect(assigns[:users].to_a).to eql([@user])
    end
  end

  describe "POST #create" do
    describe "Valid attributes" do
      it "should create new user to database" do
        expect { post :create, { user: valid_attributes } }.to change { User.count }.by(1)
      end
      it "should redirect to user page" do
        post :create, { user: valid_attributes }
        expect(response).to redirect_to(user_path(User.last))
      end
    end
    describe "invalid attributes" do
      it "should redirect to new user page" do
        post :create, { user: invalid_attributes }
        expect(response).to redirect_to(new_user_path)
      end
    end
  end

  describe "PATCH #update" do
    let(:new_attributes) { {name: 'New Name'} }
    
    before :all do 
      User.create(name: 'test user', age: 15, email: 'quyetdc.uet@gmail.com')
    end

    describe 'Valid attributes' do
      it "should update user" do
        patch :update, { id: User.last.id, user: new_attributes }
        expect(User.last.name).to eql(new_attributes[:name])
      end
      it "should have success http response status" do
        patch :update, { id: User.last.id, user: new_attributes }
        expect(response).to have_http_status(:success)
      end
    end
  end

  describe "DELETE #destroy" do
    before :each do
      User.destroy_all
      User.create(name: 'test user', age: 15, email: 'quyetdc.uet@gmail.com')
    end
    it "should decrease amount of User by 1" do
      expect {
        delete :destroy, { id: User.last.id }
      }.to change(User, :count).by(-1)
    end
    it "should redirect to users page" do
      delete :destroy, { id: User.last.id }
      expect(response).to redirect_to(:users)
    end
  end
end
```

After writing each test cases, we also have controllers defined

```
class UsersController < ApplicationController  

  def index
    @users = User.all
  end

  def show
    @user = User.find(params[:id])
  end

  def new
  end

  def edit
  end
 
  def update
    @user = User.find(params[:id])
    if @user.update(user_params)
      redirect_to user_path(id: @user.id), status: 200
    else
      render :edit, status: 400
    end
  end

  def create
    @user = User.new(user_params)
    if @user.valid?
      @user.save
      redirect_to user_path(id: @user.id)
    else
      redirect_to new_user_path
    end
  end

  def destroy
    @user = User.find(params[:id])
    @user.destroy
    redirect_to users_path
  end

  private
  def user_params
    params.require(:user).permit(:name, :age, :email)
  end
end
```

### JSON response & RSpec API

In Controller, return a json response format when action ends

```
def show
  @user = User.where(id: params[:id]).first

  if @user
      respond_to do |format|
        format.html
        format.json { render json: @user, status: :ok }
      end
  else
      respond_to do |format|
        format.html
        format.json { render json: {error: "Cannot find user"}, status: :bad_request }
      end
  end
end
```

```
# spec/rails_helper.rb
	require 'supports/request_helpers'      
	# ...
	Rspec.configure do |config|
		config.include Requests::JsonHelpers, type: :request
	end	

```

Create JSON Helper

```
# spec/supports/request_helpers.rb
module Requests
  module JsonHelpers
    def json
      @json ||= JSON.parse(response.body)
    end

    def request_headers
      {
          "Accept" => "application/json",
          "Content-Type" => "application/json"
      }
    end
  end
end
```

Create Tests

```
# spec/request/resource_name_requests_spec.rb

require "rails_helper"

RSpec.describe "User", type: :request do
  before(:all) do
    User.create(
        email: "test@example.com",
        password: 'password',
        password_confirmation: 'password',
    )
  end

  it "responds successfully with an HTTP 201 status code" do
    user_params = {user: { email: "test@example.com", password: "password"}}.to_json
    post "users/sign_in", user_params, request_headers

    expect(response).to be_success
    expect(response).to have_http_status(200)

    expect(json).to be_has_key("user")
    expect(json["user"]).to be_has_key("authentication_token")
  end

  it "responds unsuccessfully with an HTTP 401 status code" do
    user_params = {user: { email: "test@example.com", password: "wrong password"}}.to_json
    post "users/sign_in", user_params, request_headers

    expect(response).not_to be_success
    expect(response).to have_http_status(401)

    expect(json["message"]).to eql("Error with your login or password")
  end
end

```

### FEATURE SPEC

Install another gems those are capybara and selenium web driver

```
gem 'capybara'
gem 'selenium-webdriver'
```

Require capybara in 

```
# spec/rails_helper.rb
require 'capybara/rails'
require 'capybara/rspec'
```

Create new folder: ```spec/features``` and create feature tests

```
# spec/features/signin_process_spec
require 'rails_helper'
RSpec.describe 'SigninProcess', :type => :feature do
  before :all do
    User.create(:email => 'user@example.com', :password => 'password', password_confirmation: 'password')
  end

  it "signs user in" do
    	visit '/'
  	within("#new_user") do
          fill_in 'Email', :with => 'user@example.com'
          fill_in 'Password', :with => 'password'
        end

  	click_button 'Log in'

	# find => wait until appear element with id current-user-email	
  	expect(find("#current-user-email")).to have_content('user@example.com',visible: true)
  end
end
```