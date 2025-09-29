Welcome to the bubblesort wiki!

package oop;
import java.util.Scanner;

public class bubblesort {

	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		int [] arr = new int[5];// array 
		System.out.print("enter elements:");
		
		for(int i=0; i <=arr.length-1; i++) { // input array
			arr[i] = sc.nextInt();
		}
		System.out.println("array befpre");    //display output array
		for(int i=0; i<=arr.length-1; i++) {
			System.out.println(arr[i]);
			
		}
		
		//bubble sort
		boolean swap = true;
		while(swap) {
			swap = false;
		for(int i=0; i<arr.length-1; i++) {
			if(arr[i] < arr[i+1]) {
				swap = true;
			int temp = arr[i];
			arr[i] = arr[i+1];
			arr[i+1] = temp;
			}
		}
		}
			
		System.out.print("array after:");    // output of sorted array
		for(int i=0; i<=arr.length-1; i++) {
			System.out.print( arr[i] + " ");
			
		}
	}
}

