# BankAccount
import java.util.*;
public class Main{
    public static void main(String[] args){
        BankAccount account = new BankAccount(123);
        account.deposit(25);
        account.deposit(25);
        account.withdraw(15);
        System.out.println(account.getBalance());
    }
}
class BankAccount{
    private int accountNumber;
    private int balance;
    BankAccount(int accountNumber){
        this.accountNumber=accountNumber;
    }
    public void deposit(int amount){
        balance=amount+balance;
    }
    public void withdraw(int amount){
        balance=balance-amount;
    }
    public int getBalance(){
        return balance;
    }
}
