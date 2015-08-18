~~~bash
curl https://raw.githubusercontent.com/creationix/nvm/v0.11.1/install.sh | bash
source ~/.profile
nvm ls-remote | tail -n1
->   v0.12.7
nvm install 0.12.7
~~~

~~~bash
sails new --template jade # Create new sails.js app using jade template engine
npm install jade --save # Package will appear in your dependencies.
# npm install coffee-script --save
sails lift
~~~