1. Write a query to find the names, positions, batting averages, bowling averages, and membership types of cricket players whose batting averages are greater than 65. Order the Results in descending order.

<img width="522" alt="Query1 " src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/ab0b56f1-61ee-461b-885f-5d8d0207df0c">
<img width="726" alt="Query1 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/abd88ad1-079c-4333-bae4-e1e5f16b3ff5">

Query 1 retrieves information about players along with their membership type and if they have a batting average greater than 65. It helps in understanding the performance of players who are also members of the organization.

2. Write a query that can calculate the total expenses incurred in the first half of the year 2024 and provide the result. 
<img width="518" alt="Query 2" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/2b7b1997-070b-4c42-bc2a-bd83dbabd8c1">
<img width="604" alt="Query2 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/ce81750b-6755-4dfb-bd0e-7d0ab4ed8935">

Query 2 calculates the total expenses incurred between January 1, 2024, and May 31, 2024, from the financial management. It filters the data based on the transaction type being an expense and then uses the SUM() function to calculate the total amount. This is beneficial because it helps the club determine how much money was spent in the first half of the year and any updates they may need to make to their budget for the second half of the year. 

3. Write a query that showcases information such as name, position, and batting average of Bowler(position), Alice Smith. 

<img width="557" alt="Query3" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/2ff1d121-b161-4eb2-b0a0-88d01595cf54">
<img width="523" alt="Query3 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/9fa428d2-4cf3-4a48-bd2b-5e713e187a69">

Query 3 joins the MembershipManagement table and the playerProfiles table based on the memberID in the MembershipManagement table and the PlayerID in the playerProfiles table. As a result, it retrieves the name (Name), position (positionPlayed), and batting average of specific players. 

4. Write a query to find the name of the coach of each team who has qualifications that are in Level 3. 
<img width="444" alt="Query4" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/7bb29fee-32e5-4e31-9bf5-2c466b539b87">
<img width="506" alt="Query4 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/e93b9b60-c672-4d86-96ce-5685032b1756">

Query 4 joins the CoachingandDevelopment table with the teamManagement table so that it can retrieve the Coach and match them to their team. It also refines the retrieval of data to only coaches that have a qualification level of 3. 

5. Formulate an SQL query to calculate the total number of matches played and the average batting performance for each player?"
 
<img width="807" alt="Query5" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/bc6b87cb-f3cb-45f1-b4bf-2631a72979c4">
<img width="370" alt="Query5 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/1f8b6e46-e9e0-4c97-a8cb-cc119ebfb825">

Query 5 calculates the total number of matches played and the average batting average for each player. Evaluating player performance and optimizing team composition are essential for this information. Understanding players' participation and performance metrics can help adjust training programs or make strategic decisions.

6. List the Number of new members that joined in February 2024. 

<img width="433" alt="Query6" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/09deeb39-3785-443e-97a5-d5d5322a6100">
<img width="270" alt="Query6 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/c28cdba6-2525-4ee2-a711-f3c2e8890d5f">

Query 6 calculates the number of new members who have joined in the Feb 2024. It's used to assess the organization's growth trend and the effectiveness of efforts to attract new members. Analyzing membership trends can help adjust marketing strategies.

7. Write a Query that lists the players with a batting average above the overall average batting average of all players.

<img width="540" alt="Query7" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/55c264cd-26d1-432d-a9b3-5915c3712d76">
<img width="512" alt="Query7 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/0a82d919-5c0a-45fe-962d-c2601d985331">

Query 7 returns a list of players whose batting average is above the average. It helps in identifying key players and improving the overall performance of the squad. Opportunities can be given to high-performing players or considered for incentives.

8. Write a query to calculate and display the percentage change in revenue compared to the previous month. 

<img width="790" alt="Query8" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/41f2dc6e-82cd-452b-ab6a-8dae732c9647">
<img width="523" alt="Query8 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/cef3f690-7006-4ab9-b784-e5989099d450">

Query 8 calculates the percentage change in revenue for the current month compared to the previous month. Monitoring financial status and evaluating the effectiveness of revenue-generating strategies. Tracking revenue changes can inform actions to maintain the organization's financial health.

9. Write an SQL script that retrieves a comprehensive list of players who have participated in every single match throughout the tournament.

<img width="942" alt="Query9" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/16f256db-d742-40fe-9ac6-33b21b82f6f7">
<img width="987" alt="Query9 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/9deaee07-0932-4d79-8fc6-1d383953103c">

Query 9 returns a list of players who have participated in all matches. It aids in identifying key players for the team and managing player appearances. Incentives or additional training could be considered for key performing players.

10. Write an SQL query that calculates the average batting and bowling averages for cricket players and also counts the number of players whose batting average is higher than the average batting average or whose bowling average is lower than the average bowling average

<img width="604" alt="Query10" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/c12ab331-addd-4329-a7b9-39d3ef2c3ab1">
<img width="720" alt="Query10 Results" src="https://github.com/rjo82443/Cricket_Group4/assets/163200089/aeeb3cdc-d2c4-4fa9-b46f-5b057c1a6844">

Query 10 calculates the average batting and bowling averages and counts players exceeding these averages. Analyzing player performances to identify strengths and weaknesses can help develop personalized training programs and incorporate high performers into team strategies. The provided query uses three independent subqueries to calculate the average batting average, the average bowling average, and the number of players who have performed above these averages, respectively. This approach is a commonly used pattern when you need to utilize the results of aggregate functions in conjunction with other conditions.
