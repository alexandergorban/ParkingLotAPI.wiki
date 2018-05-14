# REST API:

## Cars

- Report of all machines 

  (GET) `http://localhost:43453/api/cars`

- Details on one machine 

  (GET) `http://localhost:43453/api/cars/{carId}`

> (GET) `http://localhost:43453/api/cars/5`
 
- Delete the car 

  (DELETE) `http://localhost:43453/api/cars/{carId}`

> (DELETE) `http://localhost:43453/api/cars/1`
 
- Add the car 

  (POST) `http://localhost:43453/api/cars`

Example 1:
> {
>     "Id": 11,
>     "Balance": 50,
>     "Type": 2
> }

Example 2:

> {
>     "Id": 12,
>     "Balance": 50,
>     "Type": "Motorcycle"
> }


## Parking

- Number of available seats 

  (GET) `http://localhost:43453/api/parking/freeplaces`

- Number of occupied posts 

  (GET) `http://localhost:43453/api/parking/occupiedplaces`

- General Income 

  (GET) `http://localhost:43453/api/parking/generalincome`

## Transactions

- View Transactions.log 

  (GET) `http://localhost:43453/api/transactions/file`

- Make the last minute transaction 

  (GET) `http://localhost:43453/api/transactions/time/{Last n-seconds}`

> (GET) `http://localhost:43453/api/transactions/time/1`

- Make a transaction for the last minute on one particular machine 

  (GET) `http://localhost:43453/api/transactions/car/{carId}/time/{Last n-seconds}`

> (GET) `http://localhost:43453/api/transactions/car/5/time/1`
  (if the answer: [] That funds on the balance are over, and there is no write-off, there are no transactions)

- Fill the machine balance 

  (PUT) `http://localhost:43453/api/transactions/car/balance`

Example:

> {
>     "Id": 1,
>     "Balance": 5000
> }

