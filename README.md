package javaprj3;

import java.time.LocalDateTime;
import java.util.*;

public class BankingSystem {


 static class Customer {
     private String customerId;
     private String name;
     private String email;
     private String phone;

     public Customer(String customerId, String name, String email, String phone) {
         this.customerId = customerId;
         this.name = name;
         this.email = email;
         this.phone = phone;
     }

     public String getCustomerId() { return customerId; }
     public String getName() { return name; }
     public String getEmail() { return email; }
     public String getPhone() { return phone; }

     @Override
     public String toString() {
         return String.format("%s - %s (email: %s, phone: %s)", customerId, name, email, phone);
     }
 }


 static abstract class BankAccount {
     protected String accountId;
     protected Customer customer;
     protected double balance;
     protected LocalDateTime openedAt;
     protected List<Transaction> transactions = new ArrayList<>();
     protected Loan activeLoan = null;

     public BankAccount(String accountId, Customer customer, double initialDeposit) {
         this.accountId = accountId;
         this.customer = customer;
         this.balance = Math.max(0.0, initialDeposit);
         this.openedAt = LocalDateTime.now();
     }

     public String getAccountId() { return accountId; }
     public Customer getCustomer() { return customer; }
     public double getBalance() { return balance; }
     public LocalDateTime getOpenedAt() { return openedAt; }

   
     public void deposit(double amount) {
         if (amount <= 0) throw new IllegalArgumentException("Deposit amount must be positive.");
         balance += amount;
     }

     public abstract boolean withdraw(double amount);

     public void addTransaction(Transaction t) {
         transactions.add(t);
     }

     public void setLoan(Loan loan) {
         this.activeLoan = loan;
     }

     public Loan getActiveLoan() {
         return activeLoan;
     }

     @Override
     public String toString() {
         String type = this instanceof SavingsAccount ? "Savings" : "Current";
         String loanInfo = (activeLoan == null) ? "No active loan" :
                 String.format("Loan[%s] amount: %.2f status: %s", activeLoan.getLoanId(), activeLoan.getAmount(), activeLoan.isApproved() ? "APPROVED":"PENDING/REJECTED");
         return String.format("%s Account %s | Owner: %s | Balance: %.2f | Opened: %s | %s",
                 type, accountId, customer.getName(), balance, openedAt.toLocalDate(), loanInfo);
     }
 }

 static class SavingsAccount extends BankAccount {
     private static final double MIN_BALANCE = 500.0; // example rule

     public SavingsAccount(String accountId, Customer customer, double initialDeposit) {
         super(accountId, customer, initialDeposit);
     }

     @Override
     public boolean withdraw(double amount) {
         if (amount <= 0) return false;
         double projected = balance - amount;
         if (projected < MIN_BALANCE) {
             return false;
         }
         balance -= amount;
         return true;
     }
 }

 static class CurrentAccount extends BankAccount {
     private static final double MIN_BALANCE = 0.0; 


     public CurrentAccount(String accountId, Customer customer, double initialDeposit) {
         super(accountId, customer, initialDeposit);
     }

     @Override
     public boolean withdraw(double amount) {
         if (amount <= 0) return false;
         double projected = balance - amount;
         if (projected < MIN_BALANCE) {
             return false;
         }
         balance -= amount;
         return true;
     }
 }

 static abstract class Transaction {
     protected String txnId;
     protected BankAccount account;
     protected double amount;
     protected LocalDateTime timestamp;

     public Transaction(String txnId, BankAccount account, double amount) {
         this.txnId = txnId;
         this.account = account;
         this.amount = amount;
         this.timestamp = LocalDateTime.now();
     }

     public String getTxnId() { return txnId; }
     public BankAccount getAccount() { return account; }
     public double getAmount() { return amount; }
     public LocalDateTime getTimestamp() { return timestamp; }

     public abstract String receipt();
 }

 static class DepositTransaction extends Transaction {
     public DepositTransaction(String txnId, BankAccount account, double amount) {
         super(txnId, account, amount);
     }

     @Override
     public String receipt() {
         return String.format(
             "--- DEPOSIT RECEIPT ---%nTxn ID: %s%nAccount: %s%nCustomer: %s%nAmount: %.2f%nBalance After: %.2f%nTime: %s%n-----------------------",
             txnId, account.getAccountId(), account.getCustomer().getName(), amount, account.getBalance(), timestamp
         );
     }
 }

 static class WithdrawalTransaction extends Transaction {
     private boolean successful;

     public WithdrawalTransaction(String txnId, BankAccount account, double amount, boolean successful) {
         super(txnId, account, amount);
         this.successful = successful;
     }

     @Override
     public String receipt() {
         return String.format(
             "--- WITHDRAWAL RECEIPT ---%nTxn ID: %s%nAccount: %s%nCustomer: %s%nRequested: %.2f%nStatus: %s%nBalance After: %.2f%nTime: %s%n--------------------------",
             txnId, account.getAccountId(), account.getCustomer().getName(), amount,
             successful ? "SUCCESS" : "FAILED (Insufficient/Rule Violation)",
             account.getBalance(), timestamp
         );
     }
 }

 static class Loan {
     private String loanId;
     private BankAccount account;
     private double amount;
     private int termMonths;
     private boolean approved;
     private LocalDateTime appliedAt;

     public Loan(String loanId, BankAccount account, double amount, int termMonths) {
         this.loanId = loanId;
         this.account = account;
         this.amount = amount;
         this.termMonths = termMonths;
         this.approved = false;
         this.appliedAt = LocalDateTime.now();
     }

     public String getLoanId() { return loanId; }
     public BankAccount getAccount() { return account; }
     public double getAmount() { return amount; }
     public int getTermMonths() { return termMonths; }
     public boolean isApproved() { return approved; }
     public LocalDateTime getAppliedAt() { return appliedAt; }

     public void approve() { this.approved = true; }
     public void reject() { this.approved = false; }

     @Override
     public String toString() {
         return String.format("Loan %s | Account: %s | Amount: %.2f | Term: %d months | Approved: %s | Applied: %s",
                 loanId, account.getAccountId(), amount, termMonths, approved ? "YES":"NO", appliedAt.toLocalDate());
     }
 }

 private Map<String, Customer> customers = new LinkedHashMap<>();
 private Map<String, BankAccount> accounts = new LinkedHashMap<>();
 private Map<String, Transaction> transactions = new LinkedHashMap<>();
 private Map<String, Loan> loans = new LinkedHashMap<>();

 private Scanner scanner = new Scanner(System.in);

 private int customerCounter = 1;
 private int accountCounter = 1;
 private int txnCounter = 1;
 private int loanCounter = 1;

 public static void main(String[] args) {
     BankingSystem app = new BankingSystem();
     app.seedSampleData();
     app.run();
 }

 private void seedSampleData() {
     Customer c1 = new Customer(nextCustomerId(), "Arun", "arun@example.com", "9876543210");
     customers.put(c1.getCustomerId(), c1);
     BankAccount a1 = new SavingsAccount(nextAccountId(), c1, 5000.0);
     accounts.put(a1.getAccountId(), a1);

     Customer c2 = new Customer(nextCustomerId(), "Meena", "meena@example.com", "9123456780");
     customers.put(c2.getCustomerId(), c2);
     BankAccount a2 = new CurrentAccount(nextAccountId(), c2, 2000.0);
     accounts.put(a2.getAccountId(), a2);
 }

 private void run() {
     boolean running = true;
     while (running) {
         printMenu();
         String choice = scanner.nextLine().trim();
         switch (choice) {
             case "1": addCustomer(); break;
             case "2": openAccount(); break;
             case "3": depositMoney(); break;
             case "4": withdrawMoney(); break;
             case "5": applyLoan(); break;
             case "6": displayAccountDetails(); break;
             case "7": running = false; System.out.println("Exiting. Goodbye!"); break;
             default: System.out.println("Invalid choice. Try again."); break;
         }
     }
 }

 private void printMenu() {
     System.out.println("\n=== Banking Management System ===");
     System.out.println("1. Add Customer");
     System.out.println("2. Open Account (Savings / Current)");
     System.out.println("3. Deposit Money");
     System.out.println("4. Withdraw Money");
     System.out.println("5. Apply Loan");
     System.out.println("6. Display Account Details");
     System.out.println("7. Exit");
     System.out.print("Choose an option: ");
 }

 private void addCustomer() {
     System.out.print("Name: ");
     String name = scanner.nextLine().trim();
     System.out.print("Email: ");
     String email = scanner.nextLine().trim();
     System.out.print("Phone: ");
     String phone = scanner.nextLine().trim();
     String cid = nextCustomerId();
     Customer c = new Customer(cid, name, email, phone);
     customers.put(cid, c);
     System.out.println("Customer added: " + c);
 }

 private void openAccount() {
     System.out.print("Customer ID: ");
     String cid = scanner.nextLine().trim();
     Customer c = customers.get(cid);
     if (c == null) {
         System.out.println("Customer not found. Please add customer first.");
         return;
     }
     System.out.print("Account type (S for Savings / C for Current): ");
     String t = scanner.nextLine().trim();
     System.out.print("Initial deposit: ");
     double initial = safeReadDouble();
     String aid = nextAccountId();
     BankAccount acct;
     if (t.equalsIgnoreCase("S")) {
         acct = new SavingsAccount(aid, c, initial);
     } else {
         acct = new CurrentAccount(aid, c, initial);
     }
     accounts.put(aid, acct);
     System.out.println("Account opened: " + acct);
 }

 private void depositMoney() {
     System.out.print("Account ID: ");
     String aid = scanner.nextLine().trim();
     BankAccount acct = accounts.get(aid);
     if (acct == null) { System.out.println("Account not found."); return; }
     System.out.print("Amount to deposit: ");
     double amount = safeReadDouble();
     if (amount <= 0) { System.out.println("Amount must be positive."); return; }

     acct.deposit(amount);
     String tid = nextTxnId();
     DepositTransaction dt = new DepositTransaction(tid, acct, amount);
     acct.addTransaction(dt);
     transactions.put(tid, dt);

     System.out.println("Deposit successful.");
     System.out.println(dt.receipt());
 }

 private void withdrawMoney() {
     System.out.print("Account ID: ");
     String aid = scanner.nextLine().trim();
     BankAccount acct = accounts.get(aid);
     if (acct == null) { System.out.println("Account not found."); return; }
     System.out.print("Amount to withdraw: ");
     double amount = safeReadDouble();
     if (amount <= 0) { System.out.println("Amount must be positive."); return; }

     boolean success = acct.withdraw(amount);
     String tid = nextTxnId();
     WithdrawalTransaction wt = new WithdrawalTransaction(tid, acct, amount, success);
     acct.addTransaction(wt);
     transactions.put(tid, wt);

     System.out.println(wt.receipt());
 }

 private void applyLoan() {
     System.out.print("Account ID for loan application: ");
     String aid = scanner.nextLine().trim();
     BankAccount acct = accounts.get(aid);
     if (acct == null) { System.out.println("Account not found."); return; }

     System.out.print("Loan amount requested: ");
     double amt = safeReadDouble();
     System.out.print("Term in months: ");
     int term = safeReadInt();

     double requiredCollateral = 0.20 * amt;
     boolean eligibility = acct.getBalance() >= requiredCollateral && acct.getActiveLoan() == null;

     String lid = nextLoanId();
     Loan loan = new Loan(lid, acct, amt, term);
     loans.put(lid, loan);

     if (eligibility) {
         loan.approve();
         acct.setLoan(loan);
         System.out.println("Loan APPROVED.");
     } else {
         loan.reject();
         System.out.println("Loan REJECTED due to eligibility criteria (balance or existing loan).");
     }

     System.out.println(loan.toString());
 }

 private void displayAccountDetails() {
     System.out.print("Account ID (or press Enter to list all): ");
     String aid = scanner.nextLine().trim();
     if (aid.isEmpty()) {
         if (accounts.isEmpty()) {
             System.out.println("No accounts available.");
             return;
         }
         for (BankAccount a : accounts.values()) {
             printAccountFull(a);
         }
     } else {
         BankAccount a = accounts.get(aid);
         if (a == null) { System.out.println("Account not found."); return; }
         printAccountFull(a);
     }
 }

 private void printAccountFull(BankAccount a) {
     System.out.println("\n-----------------------------");
     System.out.println(a.toString());
     System.out.println("Transactions:");
     if (a.transactions.isEmpty()) {
         System.out.println("  No transactions.");
     } else {
         for (Transaction t : a.transactions) {
             if (t instanceof DepositTransaction)
                 System.out.println("  [D] " + t.getTxnId() + " | +" + String.format("%.2f", t.getAmount()) + " | " + t.getTimestamp());
             else if (t instanceof WithdrawalTransaction)
                 System.out.println("  [W] " + t.getTxnId() + " | -" + String.format("%.2f", t.getAmount()) + " | " + t.getTimestamp());
         }
     }
     if (a.getActiveLoan() != null) {
         System.out.println("Loan: " + a.getActiveLoan().toString());
     } else {
         System.out.println("Loan: none");
     }
     System.out.println("-----------------------------");
 }

 private double safeReadDouble() {
     while (true) {
         String s = scanner.nextLine().trim();
         try {
             return Double.parseDouble(s);
         } catch (Exception e) {
             System.out.print("Invalid number. Enter again: ");
         }
     }
 }

 private int safeReadInt() {
     while (true) {
         String s = scanner.nextLine().trim();
         try {
             return Integer.parseInt(s);
         } catch (Exception e) {
             System.out.print("Invalid integer. Enter again: ");
         }
     }
 }

 private String nextCustomerId() {
     return String.format("C%03d", customerCounter++);
 }
 private String nextAccountId() {
     return String.format("A%03d", accountCounter++);
 }
 private String nextTxnId() {
     return String.format("T%04d", txnCounter++);
 }
 private String nextLoanId() {
     return String.format("L%04d", loanCounter++);
 }
}