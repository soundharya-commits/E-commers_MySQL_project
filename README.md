create database project;
 use project;
 show tables;
 describe customers;
 describe shippings;
 describe products;
 describe payments;
 describe orders;
 
 alter table customers modify account_created date;
 alter table customers modify last_login date;
 alter table orders modify order_date date;
 
 
 
 
 -- project task1 --
 /* update loyalty points for customers based on age. (Hint: age <25 then add 10 loyalty points
    between 25 and 40 then add 20 loyal points otherwise add 5 loyalty points */
    
update customers set loyalty_points = 
case
when age < 25 then loyalty_points + 10
when age between 25 and 40 then loyalty_points + 20
else loyalty_points + 5
end; 
 
-- Project task 2 --
/* Get total order value per country and classify sales category.
(Hint Sales category criteria)
sum(order_value)>100000 then "High"
sum(order_value) between 50000 and 100000 then "medium"
otherwise low */

select c.country, sum(o.order_value) as total_sales,
case 
when sum(o.order_value) > 100000 then 'high'
when sum(o.order_value) between 50000 and 100000 then 'medium'
else 'low'
end as sales_category
from customers c
join orders o on c.customer_id = o.customer_id
group by c.country;

-- project task 3 --
/* Pivot total order quantity per payment method.
Hint: (payment_method = 'credit card' then add qty(group) as
credit_card_qty
payment_method = 'paypal' then add qty(group) as pay_pal_qty
payment_method='cash' then add qty(group) as cash_qty */


select
sum(case when o.payment_method = 'credit card' then oi.quantity else 0 end) as credit_card_qty,
sum(case when o.payment_method = 'paypal' then oi.quantity else 0 end) as pay_pal_qty,
sum(case when o.payment_method = 'cash' then oi.quantity else 0 end) as cash_qty
from orders o
join order_items oi on o.order_id = oi.order_id;

-- project taks 4 -- 
/* (Joins with Subquery) Find top 3 customers by total order value and Customer_id (using Rank).
Hint:Write an SQL query to retrieve the top 3 customers who have spent the highest total
amount across all their orders.  Hint: Write an SQL query to retrieve the top 3 customers who
have spent the highest total amount across all their orders. */

select customer_id, total_spent
from (
select customer_id, sum(order_value) as total_spent,
rank() over (order by sum(order_value) desc) as rnk
from orders group by customer_id) t
where rnk <= 3;

-- project task 5 --
/*  Find products that have been ordered more than the average quantity.
Hint : Write an SQL query to identify products that are ordered in quantities higher than the
average order quantity across all products. */

select product_id from orders group by product_id
having sum(quantity) >
(select avg(quantity) from orders);

-- project task 6 -- 
/* Get all orders for a specific customer using customer_id
 Hint : stored in procedures using In parameter */
 
 create procedure get_orders_by_customer(in p_customer_id int)
 begin
 select * from orders wher customer_id = p_customer_id;
 end$$
 delimiter;
 call get_orders_by_customer(101);
 
 -- project task 7 --
 /* Return the total spending of a customer.
 Hint: stored in procedure using in our parameter and then
 return the spending customers */
 
 Delimiter $$ 

 create procedure get_total_spending(
 in p_customer_ID int,
 out total_spending decimal(10,2)
 )
 begin
     select sum(order_value)
     into total_spending
     from orders
     where customer_id = p_customer_id;
 end$$
 
 delimiter;
 call get_total_spending(101, @spend);
 select @spend;
 
-- project task 8 --
/* Automatically set loyalty points to 0 if NULL on insert.
Hint: apply triggers using before insert */

delimiter $$

create trigger before_customer_insert
before inser on customers
for each row
begin
     If new.loyalty_points is null then
        set new.loyalty_points = 0;
     end if;
 end $$
 
 delimiter;
 
 
 -- project task 9 --
 /* After a new order is inserted, deduct quantity from product stock.
 Hint: apply triggers using after insert(Insert event)
 Hint: In the concept of triggers, when an event is inserted using an
 AFTER INSERT trigger, the corresponding data should be update in the secondary table */
 
 delimiter $$
 
 create trigger after_order_insert
 after insert on order_items
 for each row
 begin
      update products
      set stock = stock - new.quality
      where product_id = new.product_id;
 end$$
 
 delimiter;
 
 
 


 
 
 
 
 
 
 
 
 
 
 # E-commers_MySQL_project
An e-commerce project using MySQL for students involves designing and implementing a database system that manages the core operations of an online store. The system uses SQL to handle data for users, products, orders, and inventory, providing a practical foundation for understanding database management and application development 
