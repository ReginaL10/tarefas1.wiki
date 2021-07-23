# env.example
  
MAIL_HOST =
MAIL_PORT =
MAIL_USER =
MAIL_PASS =

REDIS_HOST =
REDIS_PORT =

# gitinore
node_modules
.env

## pakage.js
# 
 {
  " nome " : " queuenode " ,
  " versão " : " 1.0.0 " ,
  " main " : " index.js " ,
  " licença " : " MIT " ,
  " scripts " : {
    " start: all " : " npm-run-all -p dev: * " ,
    " start: server " : " nodemon src / server.js " ,
    " start: queue " : " nodemon src / queue.js "
  },
  " dependências " : {
    " touro " : " ^ 3.11.0 " ,
    " bull-board " : " ^ 0,5.0 " ,
    " dotenv " : " ^ 8.2.0 " ,
    " expresso " : " ^ 4.17.1 " ,
    " nodemailer " : " ^ 6.3.1 " ,
    " gerador de senha " : " ^ 2.2.3 "
  },
  " devDependencies " : {
    " nodemon " : " ^ 1.19.4 " ,
    " npm-run-all " : " ^ 4.1.5 " ,
    " sucrase " : " ^ 3.10.1 "
  }
}

# nodemon.js
{
  " execMap " : {
    " js " : " sucrase-node "
  }
}


