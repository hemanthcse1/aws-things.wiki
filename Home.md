
create table users(
    id int primary key auto_increment,
    first_name varchar(255) not null,
    last_name varchar(255) not null,
    email varchar(255) not null,
    gender ENUM('male','female', 'other') not null,
    city varchar(255) not null,
    state varchar(255) not null,
    country varchar(255) not null
);