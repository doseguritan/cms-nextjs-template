## CMS Template using [Next.js](https://nextjs.org)
# This will be a template for CMS

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Feature
  - DataGrid Template
    ```
    <DataGridTemplate
      url
      title
      withToolbar
      withSearch
      withColumnAction={{
        delete: true,
        view: true,
        edit: true,
      }}
      
    />
    ```
  - Form Template
    ```
    <FormTemplate
      url
      fields={[
        {name: 'First Name', field: 'text', required: true, validation: string | function[value] | [mix or contain both] },
        {name: 'Last Name', field: 'text', required: true, validation: string | function[value] | [mix or contain both]},
      ]}
      formAction={() => {}}
      callback={(response) => {}}
    />
    ```
- 

## Tech Stack

* [Mantine](https://mantine.dev) - Page design
* [Supabase](https://supabase.com) - For authentication and database
* [Mantine Datatable](https://icflorescu.github.io/mantine-datatable/) - For datagrid
