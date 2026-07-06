# Analytics & Insightful Projects

A collection of data analysis projects where I dig into real datasets and try to answer practical business questions with pandas and visualisation.

## Projects

### Hotel Booking Reservation & Cancellation Analysis

EDA on the Hotel Booking Demand dataset — ~119,000 bookings across a city hotel and a resort hotel (2015–2017, 32 features) — to understand why guests cancel and what it costs the business.

**Questions I wanted to answer**

- Which hotel type suffers more from cancellations?
- When do cancellations peak, and does pricing play a role?
- Where are the cancellations coming from (country, booking channel)?

**What I did**

- Cleaned the data: parsed dates, dropped the sparsely populated `agent`/`company` columns, removed missing rows and an extreme ADR outlier
- Compared cancellation rates across hotel types, months, countries and market segments
- Tested the hypothesis that higher average daily rate (ADR) is associated with cancellations by plotting ADR for cancelled vs. honoured bookings over time

**Key findings**

- The city hotel has a much higher cancellation rate than the resort hotel (~42% vs ~28%)
- Cancellations peak in January while reservations peak in August
- Cancelled bookings tend to carry a higher ADR than honoured ones — price sensitivity looks like a real driver
- Portugal accounts for the large majority of cancellations in the top-10 countries
- Online travel agencies bring in ~47% of bookings and a similar share of cancellations, so channel mix matters

**Tools:** Python, pandas, matplotlib, seaborn (Jupyter Notebook)

**Run it:** open `Hotel-Booking-Reservation-and-Cancellation-Analysis/Code.ipynb` in Jupyter and point the read path at your copy of the dataset ([Hotel Booking Demand on Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)).

---

More analysis projects will be added here over time.
