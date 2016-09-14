`//als IF-Abfrage`

                `String zahl1;`
		`String zahl2;`
		
		`zahl1 = JOptionPane.showInputDialog("Bitte geben Sie eine Zahl ein: ");`
		`if(zahl1.matches("[0-9]+")){`
		    `System.out.println("erlaubt");`
		
		`} else`
		`{`
		    `System.err.println("nicht erlaubt");`
		`zahl1 = JOptionPane.showInputDialog("Bitte geben Sie eine Zahl ein: ");`
	`}`
		`zahl2 = JOptionPane.showInputDialog("Bitte geben Sie eine zweite Zahl ein: ");`

                `if(zahl2.matches("[0-9]+")){`
		    `System.out.println("erlaubt");`
		
		`} else`
		`{`
		    `System.err.println("nicht erlaubt");`
		`zahl2 = JOptionPane.showInputDialog("Bitte geben Sie eine Zahl ein: ");`

		
