Eseguire questi comandi su terminale per popolare il DB con esempi di prova:


rake db:drop:all

rake db:migrate

bundle exec rails runner "eval(File.read '/...PATH/db/script_db.rb')"