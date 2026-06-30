# codealpha
import java.util.*;
import java.io.*;

public class StockTradingPlatform {

    // Stock Class
    static class Stock {
        String symbol;
        String company;
        double price;

        Stock(String symbol, String company, double price) {
            this.symbol = symbol;
            this.company = company;
            this.price = price;
        }

        @Override
        public String toString() {
            return symbol + " - " + company + " : $" + price;
        }
    }

    // Portfolio Class
    static class Portfolio {
        HashMap<String, Integer> holdings = new HashMap<>();

        void buyStock(String symbol, int quantity) {
            holdings.put(symbol, holdings.getOrDefault(symbol, 0) + quantity);
        }

        boolean sellStock(String symbol, int quantity) {
            if (!holdings.containsKey(symbol))
                return false;

            int current = holdings.get(symbol);

            if (current < quantity)
                return false;

            if (current == quantity)
                holdings.remove(symbol);
            else
                holdings.put(symbol, current - quantity);

            return true;
        }

        void displayPortfolio() {
            if (holdings.isEmpty()) {
                System.out.println("Portfolio is Empty.");
                return;
            }

            System.out.println("\n----- Portfolio -----");
            for (String stock : holdings.keySet()) {
                System.out.println(stock + " : " + holdings.get(stock) + " shares");
            }
        }
    }

    // User Class
    static class User {
        String name;
        double balance;
        Portfolio portfolio;

        User(String name, double balance) {
            this.name = name;
            this.balance = balance;
            portfolio = new Portfolio();
        }

        boolean withdraw(double amount) {
            if (balance >= amount) {
                balance -= amount;
                return true;
            }
            return false;
        }

        void deposit(double amount) {
            balance += amount;
        }
    }

    // Market Class
    static class Market {

        HashMap<String, Stock> stocks = new HashMap<>();

        Market() {
            stocks.put("AAPL", new Stock("AAPL", "Apple", 180));
            stocks.put("GOOG", new Stock("GOOG", "Google", 140));
            stocks.put("TSLA", new Stock("TSLA", "Tesla", 250));
            stocks.put("AMZN", new Stock("AMZN", "Amazon", 130));
            stocks.put("MSFT", new Stock("MSFT", "Microsoft", 320));
        }

        void displayMarket() {
            System.out.println("\n===== Market Data =====");
            for (Stock stock : stocks.values()) {
                System.out.println(stock);
            }
        }

        Stock getStock(String symbol) {
            return stocks.get(symbol);
        }
    }

    // Save Portfolio to File
    static void savePortfolio(User user) {
        try {
            PrintWriter writer = new PrintWriter("portfolio.txt");

            writer.println("User: " + user.name);
            writer.println("Balance: $" + user.balance);

            writer.println("Holdings:");

            for (String stock : user.portfolio.holdings.keySet()) {
                writer.println(stock + " " + user.portfolio.holdings.get(stock));
            }

            writer.close();

            System.out.println("Portfolio saved to portfolio.txt");

        } catch (Exception e) {
            System.out.println("Error saving file.");
        }
    }

    // Calculate Portfolio Value
    static double portfolioValue(User user, Market market) {
        double total = user.balance;

        for (String stock : user.portfolio.holdings.keySet()) {
            int qty = user.portfolio.holdings.get(stock);
            Stock s = market.getStock(stock);

            if (s != null)
                total += qty * s.price;
        }

        return total;
    }

    // Main Method
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        User user = new User("John", 10000);

        Market market = new Market();

        while (true) {

            System.out.println("\n==============================");
            System.out.println(" STOCK TRADING PLATFORM");
            System.out.println("==============================");
            System.out.println("1. View Market Data");
            System.out.println("2. Buy Stock");
            System.out.println("3. Sell Stock");
            System.out.println("4. View Portfolio");
            System.out.println("5. Portfolio Performance");
            System.out.println("6. Save Portfolio");
            System.out.println("7. Exit");
            System.out.print("Enter Choice: ");

            int choice = sc.nextInt();

            switch (choice) {

                case 1:
                    market.displayMarket();
                    break;

                case 2:

                    market.displayMarket();

                    System.out.print("Enter Stock Symbol: ");
                    String buySymbol = sc.next().toUpperCase();

                    Stock buyStock = market.getStock(buySymbol);

                    if (buyStock == null) {
                        System.out.println("Invalid Stock.");
                        break;
                    }

                    System.out.print("Enter Quantity: ");
                    int buyQty = sc.nextInt();

                    double cost = buyQty * buyStock.price;

                    if (user.withdraw(cost)) {
                        user.portfolio.buyStock(buySymbol, buyQty);
                        System.out.println("Stock Purchased Successfully.");
                    } else {
                        System.out.println("Insufficient Balance.");
                    }

                    break;

                case 3:

                    user.portfolio.displayPortfolio();

                    System.out.print("Enter Stock Symbol: ");
                    String sellSymbol = sc.next().toUpperCase();

                    Stock sellStock = market.getStock(sellSymbol);

                    if (sellStock == null) {
                        System.out.println("Invalid Stock.");
                        break;
                    }

                    System.out.print("Enter Quantity: ");
                    int sellQty = sc.nextInt();

                    if (user.portfolio.sellStock(sellSymbol, sellQty)) {

                        user.deposit(sellQty * sellStock.price);

                        System.out.println("Stock Sold Successfully.");

                    } else {
                        System.out.println("Not Enough Shares.");
                    }

                    break;

                case 4:

                    System.out.println("\nBalance: $" + user.balance);
                    user.portfolio.displayPortfolio();

                    break;

                case 5:

                    System.out.println("Cash Balance : $" + user.balance);
                    System.out.println("Total Portfolio Value : $" + portfolioValue(user, market));

                    break;

                case 6:

                    savePortfolio(user);

                    break;

                case 7:

                    System.out.println("Thank You!");
                    sc.close();
                    System.exit(0);

                default:

                    System.out.println("Invalid Choice.");
            }
        }
    }
}
