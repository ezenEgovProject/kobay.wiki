create table auction( 
member_unq number not null, 
Auction_unq number not null primary key, 
Lcategory varchar2(10) not null, 
Mcategory varchar2(10) not null, 
sdate timestamp not null, 
edate timestamp not null, 
title varchar2(100) not null, 
image varchar2(4000) not null, 
sprice number not null, 
deliveryway varchar2(10) not null, 
deliverypee number not null, 
seller varchar2(100) not null, 
sellerphone number not null, 
detail varchar2(4000) not null, 
auction_del number(1) not null);

create sequence auction_seq increment by 1 start with 1 maxvalue 999999;

