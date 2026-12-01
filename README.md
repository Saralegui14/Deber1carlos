# Deber1carlos
/*
* Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
*/
package com.mycompany.ejercicio1java;
import java.util.Scanner;
/**
*
* @author David Ordóñez
*/
public class Ejercicio1Java {
 public static void main(String[] args) {
 Scanner sc = new Scanner(System.in);
 String nombre;
 int edad;
 String carrera;
 double estatura;
 System.out.print("Ingrese su nombre: ");
 nombre = sc.nextLine();
 System.out.print("Ingrese su edad: ");
 edad = sc.nextInt();
 sc.nextLine();
 System.out.print("Ingrese su carrera: ");
 carrera = sc.nextLine();
 System.out.print("Ingrese su estatura: ");
 estatura = sc.nextDouble();
 System.out.println("\n--- DATOS INGRESADOS ---");
 System.out.println("Nombre: " + nombre);
 System.out.println("Edad: " + edad);
 System.out.println("Carrera: " + carrera);
 System.out.println("Estatura: " + estatura);
Tarea Individual – Traducción a Java | Estructuras de Control
 }
