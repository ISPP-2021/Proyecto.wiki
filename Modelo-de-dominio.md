![modelo](https://i.imgur.com/EIvdTIx.png)

# Business

```java
public class Business extends BaseEntity {

	@NotBlank
	@Length(max = 50)
	private String name;
	@NotBlank
	@Length(max = 100)
	private String address;

	@Enumerated(EnumType.STRING)
	@Column(name = "type")
	private BusinessType businessType;

	@Column(name= "opentime")
	private LocalTime openTime;
	
	@Column(name= "closetime")
    private LocalTime closeTime;

	@Column(name = "automated")
	private Boolean automatedAccept;

	@ManyToOne()
    @JoinColumn(name ="supplier_id")
    @JsonIgnore
    private Supplier supplier;

	@OneToMany(orphanRemoval = true, mappedBy = "business", fetch = FetchType.LAZY)
	private Set<Servise> servises;

	@OneToOne(cascade = CascadeType.ALL)
	@JoinColumn(name = "option_id", referencedColumnName = "id")
	private Option option;
}
```

# Option

```java
public class Option extends BaseEntity{

    private boolean automatedAccept;

    private Integer gas;

    @Range(max=1,min=0)
    private double defaultDeposit;

    //En minutos.
    @Positive
    private int depositTimeLimit;
}
```